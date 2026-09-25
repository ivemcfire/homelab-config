# CIS / kube-bench baseline — 2026-09-25

Run: upstream kube-bench `job.yaml` (node scan, landed on k3frigate) and
`job-master.yaml` pinned to k3master. Raw output: `/tmp/kubebench-52.txt`,
`/tmp/kubebench-master-52.txt` on the respective nodes.

## Headline

**kube-bench cannot audit a k3s control plane.** It looks for `kube-apiserver`,
`kube-controller-manager` and `kube-scheduler` as separate processes with their own
flags. k3s runs all three as goroutines inside one `k3s server` process, so kube-bench
finds no arguments and records FAIL instead of N/A.

**All 17 control-plane FAILs (sections 1.2, 1.3, 1.4) are tool artifacts.** Verified
against the authoritative source, the k3s startup log:

    sudo journalctl -u k3s | grep -m1 "Running kube-apiserver" | tr " " "\n" | grep "^--" | sort

| Control | kube-bench | Actual k3s setting |
|---|---|---|
| 1.2.6/7/8 authorization-mode | FAIL | `Node,RBAC` |
| 1.2.10 AlwaysAdmit not set | FAIL | `--enable-admission-plugins=NodeRestriction` |
| 1.2.14 NodeRestriction | FAIL | set |
| 1.2.15 / 1.3.2 / 1.4.1 profiling | FAIL | `--profiling=false` on all three |
| 1.2.22 service-account-key-file | FAIL | set |
| 1.2.24 tls-cert / tls-private-key | FAIL | both set |
| 1.2.25 client-ca-file | FAIL | set |
| 1.2.26 etcd-cafile | FAIL | set |
| 1.2.29 strong ciphers | FAIL | 6 ECDHE suites set |
| 1.3.3 use-service-account-credentials | FAIL | `=true` |
| 1.3.4 service-account-private-key-file | FAIL | set |
| 1.3.5 root-ca-file | FAIL | set |
| 1.4.2 scheduler bind-address | FAIL | `127.0.0.1` |

Not credited by the tool but set: `--anonymous-auth=false`, apiserver
`--bind-address=127.0.0.1`, `--secure-port=6444`.

## Real findings — node (k3frigate, section 4)

| Control | Finding | Action |
|---|---|---|
| 4.1.3-4.1.8 | perms/ownership on `/var/lib/rancher/k3s/agent/*` | chmod 600 / chown root:root, via a script in this repo (k3s can reset these on upgrade) |
| 4.2.4 | `--read-only-port` reported non-zero | verify against startup args before changing |
| 4.2.9 | kubelet serving cert | **accepted deviation** — k3s generates its own |

## Real findings — policy (section 5) = the actual work

- 5.3.1 / 5.3.2 — **zero NetworkPolicies cluster-wide.** k3s enforces policy by default
  (kube-router controller, `network-policy` not disabled), so policies written here take
  effect immediately. → P1
- 5.2.x — no Pod Security Admission on any workload namespace; only `metallb-system`
  carries labels, and those are `privileged`. → P2
- 5.1.1 / 5.1.3 / 5.1.5 / 5.1.6 — cluster-admin bindings, wildcard roles, default SAs in
  active use, SA tokens automounted. → P3

## Accepted deviations

k3s architectural differences, not gaps: all of section 1.2/1.3/1.4 as audited by
kube-bench, plus 4.2.9. Re-audit these from the k3s startup log, not from kube-bench.

## Conclusion

Control-plane posture is sound. **Every real gap is in the policy layer.** Proceed to
P1 (default-deny NetworkPolicy), P2 (PSA), P3 (RBAC/SA minimization).
