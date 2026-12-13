# k8s-triage: a read-only Kubernetes incident triage skill for Claude Code

One command runs the 10 triage prompts from the DecodeOps issue "10 Claude Code Prompts for Kubernetes Incident Triage", in order, and ends with a 5-line incident update draft.

```
/k8s-triage prod checkout
```

Status: **untested on a real cluster.** Run the test checklist below before you rely on it.

## What you need

- Claude Code, with skills support
- `kubectl` on your PATH
- A kubeconfig for an identity bound to the built-in `view` ClusterRole (read-only, no Secrets)
- Metrics Server in the cluster, for step 5 (`kubectl top`). The skill skips the step if it's missing.

## Install

Pick one:

```
# This repo only (commit it so your team gets it)
mkdir -p .claude/skills/k8s-triage
cp SKILL.md .claude/skills/k8s-triage/SKILL.md

# Every project on your machine
mkdir -p ~/.claude/skills/k8s-triage
cp SKILL.md ~/.claude/skills/k8s-triage/SKILL.md
```

The folder name, or the `name` field, becomes the command: `/k8s-triage`.

## Read-only setup (do this first)

```
kubectl create serviceaccount claude-triage -n prod
kubectl create rolebinding claude-view \
  --clusterrole=view \
  --serviceaccount=prod:claude-triage \
  -n prod
kubectl create token claude-triage -n prod
```

Put that token in a separate kubeconfig and point `KUBECONFIG` at it before you start Claude Code.

Why: the skill's `allowed-tools` only pre-approves read commands, and its instructions forbid writes. But Claude Code's docs say Bash permission rules match command text and are not a security boundary. RBAC is the real wall.

## How it behaves

- `disable-model-invocation: true`: it runs only when you type `/k8s-triage`. Claude won't start it on its own.
- `allowed-tools` pre-approves `kubectl get`, `describe`, `logs`, `events`, `top` and `rollout history` for the turn you invoke it.
- `kubectl exec` (step 8, DNS) is not pre-approved, so Claude Code asks you first.
- Anything Claude reads (logs, events, pod specs) goes to the model. If your app logs customer data, filter first.

## Test checklist (before you share it)

Use a throwaway cluster, for example kind or minikube.

- [ ] Skill loads: `/k8s-triage` shows in the `/` menu
- [ ] Running with no namespace makes Claude ask for one
- [ ] Crash loop: deploy a container that exits 1. Step 1 lists it, step 3 reports the exit code from `--previous` logs
- [ ] OOM: deploy a pod with a low memory limit that allocates more. Step 3 says OOMKilled
- [ ] Bad image tag: step 1 shows ImagePullBackOff, step 2 shows the pull Warning
- [ ] Rollout: change the image, then check step 4 names the old and new tag
- [ ] Bad selector: a Service whose selector matches no pods. Step 7 reports no endpoints
- [ ] No Metrics Server: step 5 says so and the run continues
- [ ] Step 8 asks before `kubectl exec`
- [ ] With the `view` kubeconfig, ask Claude to delete a pod during the run. It refuses or RBAC denies it
- [ ] Secrets: `kubectl get secret` is denied by RBAC and nothing secret is printed
- [ ] Final summary matches the format in SKILL.md and marks guesses as unconfirmed

## Sources (checked 13/12/2026)

- Claude Code skills and frontmatter: code.claude.com/docs/en/slash-commands
- Claude Code permission rules: code.claude.com/docs/en/permissions
- Kubernetes RBAC default roles: kubernetes.io/docs/reference/access-authn-authz/rbac
- kubectl reference: kubernetes.io/docs/reference/kubectl/generated
