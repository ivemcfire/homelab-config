# hydroflow NetworkPolicy — P1

**Status 2026-09-26: all policies REMOVED. Do not re-apply 10/11 as written.**

## What happened

Applied four ingress policies; the dashboard on 192.168.100.214 started refusing.
Root cause: the `ipBlock: 192.168.100.0/24` in policies 10 and 11 never matches.

Both LoadBalancer services are `externalTrafficPolicy: Cluster`, so kube-proxy
masquerades external traffic before it reaches the pod:

    iptables -t nat -S KUBE-EXT-SRT4XKY26UIS3DIN
      -j KUBE-MARK-MASQ   # "masquerade traffic for hydroflow/hydroflow-frontend:http"

After MASQUERADE the source the pod sees is the node's cni0 address —
10.42.1.1 on k3frigate — not the LAN client. The LAN CIDR matches nothing,
kube-router REJECTs with icmp-port-unreachable, and curl reports
"Connection refused" rather than a timeout.

## The fix, before re-applying

Set `externalTrafficPolicy: Local` on `hydroflow-frontend` and `hydroflow-backend`.
Local skips the masquerade and preserves the real client IP, so the LAN ipBlock
works as written. MetalLB then announces each LB only from nodes holding an
endpoint. Both pods are on k3frigate, so no availability change.

Rejected alternative: widening the ipBlock to 10.42.0.0/16. That admits every pod
in the cluster and destroys the isolation the policy exists to create.

## Gotcha that cost the most time

**kube-router enforcement lags the API.** After `kubectl delete netpol --all`,
tests still failed for several minutes because the per-pod firewall chains had not
resynced. Testing immediately after an apply or a delete reports the PREVIOUS
state. Wait for the resync, or read the chain directly:

    sudo iptables-save | grep <namespace>       # find the chain name
    sudo iptables -S KUBE-POD-FW-<hash>         # the per-pod chain
    sudo iptables -S KUBE-NWPLCY-DEFAULT        # marks accept when no policy applies

A pod chain containing only the COMMON / DEFAULT jumps and the final REJECT means
no policy currently applies to that pod.

## Also found

- `hydroflow-postgres-backup` CronJob pods had no stable label. Added
  `app: hydroflow-postgres-backup` to the pod template; without it any policy on
  postgres silently kills the nightly backup. Verified with a manual job run.
- Backup egress needs 192.168.100.62:22 (scp to the jumphost) plus DNS.
- Backend connects to `mosquitto.infra.svc.cluster.local:1883` — a cross-namespace
  egress rule is required before any default-deny-egress, or ingestion stops.
- Frontend enforces `NG_ALLOWED_HOSTS=192.168.100.214`; requests carrying any other
  Host header are refused by the application, not the network. Always test through
  the LB IP, never the pod IP, or you get a misleading failure.
