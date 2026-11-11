# Pod Security Admission labels — applied 2026-11-11

Checked first with `kubectl label --dry-run=server`, which lists every running pod
that would violate the level. Enforce only rejects NEW pods, so a wrong label shows up
at the next restart, not today — hence the dry run.

| Namespace | enforce | warn / audit | Why not stricter |
|---|---|---|---|
| chickenflow, hydroflow, gitea, infra, reloader, gpu-inference, default | baseline | restricted | no pod sets runAsNonRoot / drops capabilities yet — visible as warnings on every apply |
| home-assistant | baseline | restricted | image runs s6-overlay as root (AD-009 in the v2 repo) |
| frigate | privileged | baseline | hostPath for config and recordings, NVIDIA runtime |
| monitoring | privileged | baseline | node-exporter needs host network, host PID and hostPath |
| buildkit | privileged | baseline | buildkitd runs privileged |
| smarter-device-manager | privileged | baseline | device plugin: hostPath into /dev and the kubelet socket dir |
| metallb-system | privileged | privileged | speaker is hostNetwork (label predates this work) |
| kube-system, kube-public, kube-node-lease | unlabelled | — | system namespaces, left at the cluster default |

`privileged` is written out rather than left blank on purpose: an explicit label with a
reason is a decision, a missing label is an oversight.

    for ns in chickenflow hydroflow gitea infra reloader gpu-inference default; do
      kubectl label --overwrite ns $ns pod-security.kubernetes.io/enforce=baseline \
        pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/audit=restricted
    done
    for ns in frigate monitoring buildkit smarter-device-manager; do
      kubectl label --overwrite ns $ns pod-security.kubernetes.io/enforce=privileged \
        pod-security.kubernetes.io/warn=baseline pod-security.kubernetes.io/audit=baseline
    done
