---
name: k8s-triage
description: Read-only Kubernetes incident triage. Runs 10 checks in order (blast radius, Warning events, crash reason, what changed, memory, node health, Service endpoints, DNS, log grouping) and drafts a short incident update. Never changes the cluster.
when_to_use: Use when someone reports a Kubernetes outage, 5xx errors, crash-looping or pending pods, or asks to triage a namespace or workload.
argument-hint: "[namespace] [deployment-or-service]"
arguments: [namespace, target]
disable-model-invocation: true
allowed-tools: Bash(kubectl get *) Bash(kubectl describe *) Bash(kubectl logs *) Bash(kubectl events *) Bash(kubectl top *) Bash(kubectl rollout history *)
---

# Kubernetes incident triage (read-only)

Namespace: $namespace
Target workload or Service: $target

If the namespace is empty, ask for it before running anything. If the target is empty, work out the most affected workload in step 1 and say which one you picked.

## Rules

- Read only. Run only `kubectl get`, `describe`, `logs`, `events`, `top` and `rollout history`.
- Never run `delete`, `apply`, `create`, `edit`, `patch`, `replace`, `scale`, `set`, `label`, `annotate`, `rollout undo`, `rollout restart`, `cordon`, `drain`, `uncordon` or `taint`. If a fix needs one of these, write the exact command in your final summary for the human to run.
- `kubectl exec` is only for step 8, and only after the human approves it.
- Never read or print Secrets. If a command is refused by RBAC, say so in one line and move on to the next step.
- Every claim in the summary must come from output you saw in this session. Mark anything you infer as "unconfirmed".
- Keep each step's result to 1 to 3 lines. No raw dumps.

## Steps

Run them in this order. Skip a step only if an earlier step already answered it, and say you skipped it.

1. **Blast radius.** `kubectl get pods -n $namespace -o wide`. List pods whose STATUS is CrashLoopBackOff, Pending, ImagePullBackOff, Error, OOMKilled, or that have a high RESTARTS count. Group them by owner. Do not filter on `status.phase`: a crash-looping pod can still be in phase Running.
2. **Warning timeline.** `kubectl events -n $namespace --types=Warning`. Show a short timeline, oldest first, grouped by reason and object. Name the first Warning, not the loudest. Events expire (1 hour by default on the API server), so run this early.
3. **Why did it die?** For the worst pod from step 1: `kubectl describe pod <pod> -n $namespace` and `kubectl logs <pod> -n $namespace --previous --tail=50`. State the last terminated reason and exit code in one line: OOMKilled, app error, or failed probe.
4. **What changed?** `kubectl rollout history deployment/<deployment> -n $namespace`, `kubectl get rs -n $namespace`, then `kubectl describe rs` on the current and previous ReplicaSet. Compare image, env, resource limits and mounted ConfigMaps. Note that editing a ConfigMap does not create a new ReplicaSet, so check the ConfigMaps the pods mount with `kubectl get configmap <name> -n $namespace -o yaml`.
5. **Memory pressure.** `kubectl top pod -n $namespace --sort-by=memory --containers`. Compare usage with each container's memory limit and flag anything above 80%. If `kubectl top` fails, say Metrics Server is likely missing and move on.
6. **Is it the node?** If the unhealthy pods share a node: `kubectl describe node <node>`. Report the Ready, MemoryPressure, DiskPressure and PIDPressure conditions and recent node events.
7. **Service with no backends.** If the target is a Service, or step 1 points at one: `kubectl get endpointslices -n $namespace -l kubernetes.io/service-name=<svc>` and `kubectl get pods -n $namespace --show-labels`. Check that the selector matches pods and that those pods are ready.
8. **DNS sanity check.** Only if errors mention DNS, timeouts to external hosts, or name resolution. Ask the human first, then `kubectl exec <pod> -n $namespace -- cat /etc/resolv.conf`. Report the search domains and the ndots value.
9. **Group the errors.** `kubectl logs deployment/<deployment> -n $namespace --all-pods=true --since=15m`. Group error lines by type, count each type, and give the first timestamp for each.
10. **Incident update.** Write a 5-line update: impact, start time, suspected cause, what to check next, next update time. Use only facts from steps 1 to 9. Mark anything unconfirmed. Do not send it anywhere. The human sends it.

## Final summary format

```
TRIAGE: <namespace>/<target>   <time of run>

Blast radius:   ...
First warning:  ...
Crash reason:   ...
What changed:   ...
Resources:      ...
Node:           ...
Endpoints:      ...
DNS:            ...  (or "skipped")
Top errors:     ...

Suspected cause (unconfirmed unless stated): ...
Suggested next command for a human to run: ...

Incident update draft:
1. Impact: ...
2. Started: ...
3. Suspected cause: ...
4. Checking next: ...
5. Next update: ...
```
