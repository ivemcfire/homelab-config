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

---

## 2026-09-27 — moved to ingress-mediated north-south

`externalTrafficPolicy: Local` was REJECTED as the fix. MetalLB's L2Advertisement
pins every LB IP to k3master over wan0 (`nodeSelectors: kubernetes.io/hostname:
k3master`), and the hydroflow pods run on k3frigate — Local would have dropped all
external traffic. The comment already in `apps/hydroflow-frontend/svc.yaml` said so.

Instead: hydroflow now goes through Traefik (`apps/hydroflow-frontend/ingress.yaml`,
host `hydroflow.lab`, ingressClass traefik, LB .200). Traffic arrives from a *pod*,
so policies are selector-based and the masquerade problem disappears entirely.

Policies now in force:

| File | Rule |
|---|---|
| 00 | default-deny ingress, whole namespace |
| 10 | frontend:4000 from kube-system/traefik pods only |
| 11 | backend:3000 from frontend pods only |
| 12 | postgres:5432 from backend + backup pods only |

Verified: ingress 200; LB .214 direct now blocked (intended — the LAN path is no
longer trusted); unlabeled pod to postgres blocked; default-ns to frontend blocked;
default-ns to backend blocked; backup CronJob completes.

### Open: the browser's data path

The Angular bundle contains no hardcoded backend host, so it uses same-origin or
runtime-constructed URLs. The frontend Express does NOT proxy `/api` (404), and the
backend 404s on every guessed path, so the real API prefix is unknown. The backend
also serves a WebSocket at `/ws`.

Needs one browser check (devtools Network tab) to see what host, port and path the
XHR and WS calls actually use. Then add the matching path rule to the Ingress so
everything is same-origin through .200, e.g.

    - path: /api
      backend: {service: {name: hydroflow-backend, port: {number: 3000}}}

Until that is settled the dashboard renders but may show no data.

### Still to do

- MetalLB SPOF: all LB IPs announced only from k3master over wan0, the NIC that has
  wedged twice. Scheduled as its own session.
- Egress policies (20/21/22) written but NOT applied. Needs mosquitto.infra:1883 for
  the backend before default-deny-egress goes on.
- `hydroflow.lab` needs a hosts entry or local DNS: `192.168.100.200 hydroflow.lab`

---

## 2026-09-27 — hydroflow CLOSED OUT

Nine policies in force: default-deny both directions, plus six explicit allows.

| File | Direction | Rule |
|---|---|---|
| 00 | ingress | default-deny, whole namespace |
| 01 | egress | default-deny, whole namespace |
| 10 | ingress | frontend:4000 from kube-system/traefik pods only |
| 11 | ingress | backend:3000 from frontend pods only |
| 12 | ingress | postgres:5432 from backend + backup pods only |
| 20 | egress | DNS 53 UDP/TCP to kube-system, all pods |
| 21 | egress | backend to postgres:5432, infra/mosquitto:1883, and 443 to the public internet with every RFC1918 range excluded |
| 22 | egress | backup to postgres:5432 and 192.168.100.62:22 |
| 23 | egress | frontend to backend:3000 |

### The browser data path, finally answered

The Angular SSR server **does** proxy. Backend routes, read out of `/app/dist/routes.js`
in the running container: `/api/state`, `/api/telemetry`, `/api/activities`,
`/api/ai/insight`, `/healthz`, `/readyz`, `/sensor`, `/ws`. Everything is same-origin,
so one Ingress host serves the whole application. The earlier `/api/readings` probe
returned 404 because that route does not exist — it proved nothing.

`/api/ai/insight` calls `generativelanguage.googleapis.com`, which is why the backend
needs public 443. Sensor ingestion is MQTT to `mosquitto.infra`, not HTTP, so nothing
external ever needed a route to the backend.

### Services released

- `hydroflow-frontend` LoadBalancer .214 → ClusterIP
- `hydroflow-backend` LoadBalancer .208 → ClusterIP
- `postgres-nodeport` **deleted** — it exposed the database on every node at :32035,
  had no manifest in this repo, and was referenced nowhere. Pure drift.

Two MetalLB addresses returned to the pool. Probe Host headers and `NG_ALLOWED_HOSTS`
moved from the retired IP to `hydroflow.lab`.

### Second diagnostic trap — ephemeral pods outrun the policy controller

A `kubectl run --rm` test pod lives about five seconds. kube-router may not have
programmed its firewall chain before the command runs, so an **egress** test from a
throwaway pod reports "allowed" no matter what the policy says. Four consecutive runs
over 75 seconds all showed a false pass.

Ingress tests are unaffected, because the governed pod is the long-lived destination.
For egress, create a pod that sleeps, wait, then exec:

    kubectl -n <ns> run egtest --image busybox:1.28 --restart Never --command -- sleep 900
    kubectl -n <ns> wait --for=condition=ready pod/egtest --timeout 60s
    # wait ~45s more, then:
    kubectl -n <ns> exec egtest -- sh -c "nc -z -w 3 <target> <port>; echo \$?"

Verified from a long-lived unlabeled pod: LAN blocked, postgres blocked, internet
blocked, DNS allowed. Exactly the intent.

### Final state, verified

| Check | Result |
|---|---|
| `/healthz` via ingress | 200, db true, mqtt connected |
| `/api/state` via ingress | 200 |
| `/ws` upgrade via ingress | 101 |
| .214, .208, :32035 | all dead |
| unlabeled pod → postgres / LAN / internet | blocked |
| DNS from any pod | allowed |
| backup CronJob | completes, ships to .62 |

### Note on data

`tank_A` is the only device in `/api/state` and its last reading is 2026-03-12. That is not
a fault: the sensor hardware is not deployed yet. The row is leftover bench data. Nothing to
chase here, and no staleness alert until a sensor is actually in the field.

---

## 2026-11-11 — every application namespace now has policies

| Namespace | Policies | Shape | North-south |
|---|---|---|---|
| hydroflow | 9 | default-deny both ways | Traefik `hydroflow.lab` |
| chickenflow | 7 | default-deny both ways | Traefik `chickenflow.lab`, LB .211 released |
| frigate | 8 | default-deny both ways | LB .209 kept (RTSP/WebRTC, LAN replay) + Cloudflare tunnel |
| infra (mosquitto) | 2 | default-deny both ways, no egress at all | LB .207 kept (raw MQTT) |
| gitea | 3 | default-deny both ways | LB .206 kept (registry + git ssh) |
| monitoring | 4 | ingress default-deny, egress open (reason in the file) | LB .201/.202 kept |
| buildkit | 1 | ingress default-deny, egress open (reason in the file) | none |
| home-assistant | 3 | default-deny both ways, born with them | Traefik `ha.lab` (manifests in the v2 repo) |

Not covered, deliberately: `gpu-inference` and `smarter-device-manager` (phone nodes —
enforcement there is unverified and in-pod DNS is already broken), `kube-system`,
`metallb-system`, `reloader`, `default` (empty apart from a finished kube-bench job).

### Which source address a policy sees for LoadBalancer traffic

All LB addresses are announced by k3master, and every Service is
`externalTrafficPolicy: Cluster`. kube-router evaluates policy in FORWARD; the
masquerade happens afterwards in POSTROUTING. So it depends on where the pod is:

| Pod runs on | Policy sees | Why |
|---|---|---|
| another node (frigate, gitea, mosquitto on k3frigate) | `10.42.0.0` — k3master`s flannel.1 | the packet left k3master already masqueraded; the far node enforces |
| k3master itself (grafana, prometheus) | the real client, e.g. `192.168.100.x` or a Tailscale `100.x` | k3master enforces before it masquerades |
| client is a pod on node N dialing the LB address | `10.42.N.0` | masqueraded on the client`s node |

Getting this wrong cost ~10 minutes of LAN access to Grafana and Prometheus: the rule
was written for the first row and the pods are in the second. Caught by testing from
the laptop, not from k3master — a test from the node itself always passes, because
kube-router allows node-local traffic to its own pods.

### Limits that policy cannot fix

- A pod that dials an LB address instead of the Service name is masqueraded and looks
  like LAN traffic. Namespaces with default-deny egress cannot do this; others can.
- Both mosquitto brokers still run `allow_anonymous true`. Policy narrows who can
  connect; it does not authenticate them.
- hostNetwork pods (node-exporter, metallb speaker, device plugins) are outside
  NetworkPolicy entirely.
- Established connections survive a new policy. Every check here opened a NEW
  connection after the policy was programmed; a healthy dashboard proves nothing.

### Pre-existing, not caused by this work

cam19_yicam, cam21 and cam22 were at 0 fps before the first Frigate policy was applied
(their RTSP port timed out in the before-test as well).
