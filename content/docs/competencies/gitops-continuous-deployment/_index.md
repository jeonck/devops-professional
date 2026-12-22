---
title: "GitOps & Declarative Deployment"
linkTitle: "GitOps & Declarative Deployment"
weight: 30
---

## Why This Matters in 2026

The question that matters in production is no longer "who changed something on the server" — it's **can the entire system state be reconstructed from Git alone**. GitOps has won the argument because it converts deployment into a reviewable, auditable, revertible Git history instead of a sequence of one-off operator actions. By 2026, progressive delivery patterns — canary, blue-green, rolling — are no longer a manual ritual run by a release engineer watching dashboards; they're expected to be codified, automated, and triggered by the same Git-driven control loop that manages everything else. A professional who can only describe "what we deployed" is behind; the bar is now "what does Git say, and does the cluster agree with it."

{{< callout type="info" >}}
The real test of GitOps maturity isn't whether you run Argo CD or Flux — it's what happens during a drift incident. If your answer to "the cluster doesn't match Git" is a manual `kubectl edit`, you've quietly reintroduced the exact problem GitOps was supposed to eliminate.
{{< /callout >}}

## Core Skills & Tools

- Operating **Argo CD** or **Flux** as the source of truth for cluster state in production, not just in a demo cluster
- Designing environment promotion through branching or **Kustomize overlays** (base + per-environment overlays) rather than templated copy-paste manifests
- Building **drift detection** and choosing the right **auto-sync policy** (auto-sync vs. manual sync, self-heal, prune) per environment risk profile
- Automating **progressive delivery** — canary, blue-green, and rolling rollouts — via Argo Rollouts, Flagger, or native Flux/Argo CD hooks, with automated analysis and rollback gates
- Handling secrets in a GitOps-safe way using **sealed-secrets**, **external-secrets**, or **SOPS**, so encrypted material can live in Git without leaking plaintext
- Designing **multi-cluster** and **multi-tenant** Argo CD/Flux topologies (hub-and-spoke control planes, per-team or per-namespace isolation)
- Structuring **app-of-apps** (or Flux Kustomization-of-Kustomizations) patterns to manage fleets of applications declaratively at scale

## What You Must Have Operated

- Run Argo CD or Flux in production across at least one genuinely multi-environment setup (e.g., dev/staging/prod), not just a single cluster
- Defined and enforced a drift policy, and personally handled a real drift incident where live cluster state diverged from Git
- Executed a production rollback purely through a **Git revert** — no manual server intervention, no out-of-band `kubectl` patch
- Designed or operated an app-of-apps or multi-tenant topology serving more than one team or application portfolio

## Evidence You Can Show

| Artifact | What it proves |
|---|---|
| Argo CD/Flux application manifests (repo excerpt) | You can structure declarative deployments, not just point a tool at a folder |
| Environment promotion diagram (dev → staging → prod via overlays/branches) | You understand controlled, auditable promotion rather than ad hoc environment drift |
| Drift incident write-up | You've handled the failure mode GitOps is supposed to prevent, and resolved it the GitOps way |
| Rollback time report (Git revert to stable state) | You can quantify how fast Git-driven recovery actually is under pressure |

## KPIs & Metrics

- **Deployment reproducibility** — percentage of live cluster state that can be explained, end-to-end, by what's committed in Git
- **Rollback time** — elapsed time from "revert merged" to "stable state restored" in production
- **Drift incident rate** — frequency of detected divergence between desired (Git) and live cluster state per month
- **Sync success rate** — percentage of sync operations that complete cleanly without manual intervention or hook failure
- Supporting metrics: time-to-promote across environments, percentage of secrets managed via GitOps-safe tooling, canary analysis pass rate

## Maturity Levels

| Level | What you can demonstrate |
|---|---|
| **Associate** | Can read Argo CD/Flux dashboards, understands sync state (Synced/OutOfSync, Healthy/Degraded), and can explain what GitOps changes about deployment |
| **Professional** | Has configured and operated Argo CD or Flux for a real application across multiple environments using overlays or branching, including basic drift detection |
| **Senior** | Has designed and enforced a drift/auto-sync policy, automated a progressive delivery pattern (canary/blue-green/rolling), and resolved a live drift incident without manual cluster edits |
| **Principal** | Has had their GitOps topology, drift policy, and rollback approach adopted as the org-wide standard across multiple teams, including multi-cluster or multi-tenant design |

## Proof Statements You Can Use

- "Migrated 14 services from manual `kubectl apply` deployments to Argo CD, cutting average rollback time from 45 minutes to under 3 minutes via Git revert."
- "Designed a Kustomize overlay structure across 3 environments that reduced environment-specific deployment errors by 80% over two quarters."
- "Resolved a production drift incident caused by an out-of-band hotfix by re-establishing Git as the single source of truth, then enforced self-heal sync policy across 9 namespaces to prevent recurrence."
- "Built an app-of-apps topology managing 40+ microservices across 5 clusters, achieving 99% sync success rate with zero manual interventions in 6 months."

## Field Cases

Real incident write-ups from [ICT Problem Notes](https://fieldcases.metacog.co.kr/problems/) that exercise this competency:

- [The fix is deployed, the rollout succeeded, and a third of requests still hit the old bug](https://fieldcases.metacog.co.kr/problems/the-fix-is-deployed-and-a-third-of-requests-still-hit-the-old-bug)
- [Database CPU hits 100% for forty seconds, at a time that moves with each deploy](https://fieldcases.metacog.co.kr/problems/database-cpu-hits-100-percent-for-forty-seconds-at-a-time-that-moves-with-each-deploy)

## Hands-On Labs

Step-by-step labs from [handson](https://handson.metacog.co.kr/#/notes) — install guides, runbooks and playbooks that were actually run, not just read:

- [Argo CD HA install with Helm — from empty cluster to first sync](https://handson.metacog.co.kr/#/note/01-install~argocd-helm-ha-install)
- [Argo Rollouts — a canary deploy, its numbers, and recovering from a bad one](https://handson.metacog.co.kr/#/note/01-install~argo-rollouts-canary-kind)
- [Topic of the day — canary rollouts with Argo Rollouts on top of Argo CD](https://handson.metacog.co.kr/#/note/05-daily~2026-08-10-argo-rollouts-canary)
- [Topic of the day — mutual TLS for Argo CD's repo-server (new in 3.5)](https://handson.metacog.co.kr/#/note/05-daily~2026-08-15-argocd-repo-server-mtls)
- [Topic of the day — Argo CD 3.6 makes Server-Side Diff the default for ServerSideApply=true Applications](https://handson.metacog.co.kr/#/note/05-daily~2026-11-20-argocd-3-6-server-side-diff-default)
- [Topic of the day — Argo CD 3.6's rollback RBAC action is opt-in, and `sync` silently grants it until you turn the switch on](https://handson.metacog.co.kr/#/note/05-daily~2026-12-08-argocd-rollback-rbac)
- [Topic of the day — Flux v2.10.2 verifies OCI layer digests after extraction, not just at download](https://handson.metacog.co.kr/#/note/05-daily~2026-12-13-flux-oci-layer-digest-verification)
- [Topic of the day — the Flux Operator's Web UI, and the "page" it returns 200 for instead of 404](https://handson.metacog.co.kr/#/note/05-daily~2026-12-22-flux-operator-web-ui)

## Checklists

Run-before-you-ship lists from [IT Checklists](https://checklists.metacog.co.kr/docs/) — use them as the review gate behind the evidence above:

- [Release Day Runbook](https://checklists.metacog.co.kr/docs/devops/release-day/)

## Reference Library

Background chapters, ready-to-fill documents and pipeline walkthroughs from the sibling sites — see the full [Reference Library](../../references) for everything else:

**Architecture Field Notes** — [Progressive Delivery](https://architectures.metacog.co.kr/docs/delivery/progressive-delivery/) · [Rollback Is a Feature](https://architectures.metacog.co.kr/docs/delivery/rollback/)

**Automation Playbook** — [The GitOps Operating Model](https://automations.metacog.co.kr/docs/gitops-platform/gitops-model/) · [Progressive Delivery](https://automations.metacog.co.kr/docs/gitops-platform/progressive-delivery/)

**Templates** — [Deployment Runbook](https://templates.metacog.co.kr/docs/development-release/deployment-runbook/) · [Release Notes](https://templates.metacog.co.kr/docs/development-release/release-notes/)

**Pipeline Field Guide** — [Deploy Request](https://jeonck.github.io/pipelines/docs/deploy-request/) · [Feature Rollout](https://jeonck.github.io/pipelines/docs/feature-rollout/)
