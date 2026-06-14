# Deployment Workflow

This doc covers how changes get built and shipped: the CI/CD pipeline design (Topic 10) and how a
change moves from a pull request to production (Topic 13). How the pipeline logs in to AWS is in
[security-model.md](security-model.md#logging-in-to-aws-oidc).

---

## Principles

1. **Everything goes through a pull request.** When you open a PR, the pipeline shows a *preview* of
   the change; it only gets applied after the PR is merged and approved. People approve a real
   preview, never a guess.
2. **One shared pipeline, reused everywhere.** The pipeline is the same for every team; only the
   strictness of the approvals and which account it targets change. No copy-pasted pipeline files
   across 50 teams.
3. **No servers, no stored keys.** The pipeline runs on GitHub's infrastructure and logs in to AWS
   keylessly.
4. **The pipeline makes the changes, not people.** Engineers don't hold permanent change-access to
   Staging or Prod.

---

## How many pipelines, and how are they shared?

The real pipelines are **shared and owned by the platform team** (in the `github-workflows` repo).
Each team's repo has a tiny file that just *calls* them. So there are about **3 shared pipelines
total**, not 50 copies:

| Shared pipeline | What it does |
|---|---|
| `terragrunt-plan.yml` | On a PR: check formatting → lint → security scan → policy check → secret scan → build a preview → post it on the PR (see [Security & compliance scanning](#security--compliance-scanning)) |
| `terragrunt-apply.yml` | After merge + approval: apply the **exact previewed change** to the target account |
| `drift-detect.yml` | On a schedule: check whether anything was changed outside the pipeline (see operational-model) |
| `module-release.yml` | When a module is tagged: test it → generate docs → publish the version |

```yaml
# live-bu-a/.github/workflows/deploy.yml  (the only CI file each team writes)
name: deploy
on:
  pull_request:
  push: { branches: [main] }

jobs:
  plan:
    if: github.event_name == 'pull_request'
    uses: org/github-workflows/.github/workflows/terragrunt-plan.yml@v2  # pinned
    with:    { bu: bu-a }
    secrets: inherit

  apply:
    if: github.ref == 'refs/heads/main'
    uses: org/github-workflows/.github/workflows/terragrunt-apply.yml@v2
    with:    { bu: bu-a }
    secrets: inherit
```

The shared pipelines have version numbers (like `@v2`), just like modules — so a pipeline change rolls
out to teams in a controlled way, not all at once.

---

## What happens from pull request to production

![PR → plan → apply flow](../diagrams/deployment-flow.drawio.svg)

> 📐 Edit: [deployment-flow.drawio](../diagrams/deployment-flow.drawio)

- **The preview uses a look-only login; applying uses a separate change login.** A PR can never change
  anything.
- **Apply the exact preview, don't rebuild it.** The preview that was reviewed on the PR is saved and
  applied as-is — so what was approved is *exactly* what ships. (No surprises between "what we
  reviewed" and "what got applied," which is what auditors care about.)
- **Only check what changed.** A PR only previews the parts it actually touched — essential when there
  are 150+ separate setups.
- **The preview is posted on the PR** so reviewers see exactly what will change. If a change would
  **delete or replace a database** (or other data), it gets a `danger` label and needs an extra
  approver.

---

## Security & compliance scanning

Every PR runs a **security stage before the preview is built**, and the merge is **blocked if anything
fails** — so insecure or non-compliant code can never reach an apply. These are the actual ordered
steps:

```yaml
# github-workflows/.github/workflows/terragrunt-plan.yml  (security stage, runs before plan)
steps:
  - uses: actions/checkout@v4

  # 1. Format + syntax
  - run: terraform fmt -check -recursive
  - run: terragrunt run-all validate

  # 2. Lint / best practices
  - uses: terraform-linters/setup-tflint@v4
  - run: tflint --recursive

  # 3. IaC misconfiguration & vulnerability scan  ← the "vuln scan" for Terraform
  - uses: aquasecurity/tfsec-action@v1            # fast, Terraform-native rules
  - uses: bridgecrewio/checkov-action@v12         # broad policy + CVE/misconfig coverage
    with: { directory: ., framework: terraform, soft_fail: false }

  # 4. Org policy-as-code gate (runs against the plan JSON)
  - run: terragrunt run-all plan -out=tfplan && terraform show -json tfplan > plan.json
  - run: conftest test plan.json --policy ./policy   # OPA: encryption, no-public, tags, regions

  # 5. Secret scanning (no creds/keys committed)
  - uses: gitleaks/gitleaks-action@v2
```

### What each check catches

| Check | Tool(s) | What it catches |
|---|---|---|
| **Misconfiguration / vulnerability scan** | **tfsec + checkov** | Unencrypted storage/databases, anything left open to the public, over-broad permissions, missing logging, known-insecure settings |
| Lint | tflint | AWS-specific mistakes, outdated syntax, bad defaults |
| Policy check | OPA/Conftest | *Our* rules on the actual change: required labels, approved regions, nothing open to the world, no all-powerful permissions |
| Secret scanning | gitleaks / trufflehog | Hard-coded keys, tokens, or passwords in the change |
| **Dependency safety (ongoing)** | Dependabot / Renovate + version-pinning | Known vulnerabilities in tools/modules; everything locked to an exact version |

> Why two misconfiguration scanners? **tfsec** is fast and Terraform-focused (great quick feedback);
> **checkov** covers more ground. Running both catches the most; either can be dropped if it feels
> redundant.

The **same scans run when a module is published**, so safety is enforced both when a building block is
created *and* when a team uses it.

**Not included (that's the app team's job):** scanning the actual application container images (e.g.
with Trivy) belongs to the app delivery pipeline. This platform builds the registry and the cluster;
app teams scan what they put into them.

---

## Who approves changes

Enforced with **GitHub Environments**, **branch protection**, and **CODEOWNERS** (file-ownership
rules):

| Environment | Auto-applied? | Approvals needed | Extra controls |
|---|---|---|---|
| **Dev** | Yes (on merge) | 1 reviewer | Fast feedback, low risk |
| **Staging** | No — needs approval | 1 approver (the team) | Preview reviewed before applying |
| **Prod** | No — needs approval | **2 approvers**, incl. platform + team | Locked to the `main` branch; optional time window / change ticket |

Because the change-login is only handed to the pipeline *after* the approval passes, **approval is
enforced by the system, not just a rule.**

**No one can approve their own production change:** the Prod approval setting **excludes the person who
wrote the change**, so they can't approve it themselves. Combined with the change-login only working
from the approved `main` branch (never from someone's laptop), this guarantees the writer, the
approver, and the thing that applies the change are all separate (see
[security-model.md](security-model.md)).

---

## Promotion model

> **Promoting infrastructure is different from promoting an app.** There's no built file to move — we
> promote a **proven version number**, not a Git branch.

### Trunk-based, version-pin promotion ✅ (recommended)

- **`main` is the single source of truth.** No long-lived per-environment branches — those drift apart
  ("works on the dev branch, but staging is different now").
- **Each environment is a folder that points at a module version:**

```
dev/rds/terragrunt.hcl     →  source = "...//rds?ref=v1.4.0"   # newest, test it here first
staging/rds/terragrunt.hcl →  source = "...//rds?ref=v1.3.0"
prod/rds/terragrunt.hcl    →  source = "...//rds?ref=v1.3.0"   # the proven version
```

- **Promoting = a small PR** that bumps the version number for the next environment up. The *exact
  version that worked in Dev* is what moves to Staging, then Prod.

```
PR merges to main
   ├─ DEV     auto-applied      (test / let it run a while)
   ├─ STAGING promote: bump version + approve   (same version)
   └─ PROD    promote: bump version + 2 approvals + time window  (proven version)
```

### Why not a branch per environment?

Some teams keep long-lived `dev`/`staging`/`main` branches and copy changes between them. **We avoid
that:** the branches drift apart, cause merge conflicts, and it's widely discouraged for
infrastructure.

### Note on scaling

At 50+ teams, we add **change detection** so each PR only works on the parts it touched. We considered
running tools like **Atlantis** or Flux's **tofu-controller** to orchestrate this, but rejected them —
they need their own servers and a second login path, which goes against the no-servers approach.
**Digger** is a reasonable add-on if we ever need richer orchestration without running a server.

---

## What specifically protects production

1. The Prod environment is locked to the `main` branch and needs 2 approvals.
2. The Prod change-login only works from the right repo, branch, and environment — a non-prod run
   can't even get it.
3. The approver **can't be the person who wrote the change**.
4. Apply uses the **exact reviewed preview** (not a rebuild).
5. Optional: a required change-ticket or time window.

---

## The audit trail

Every production change leaves a complete, connected paper trail — the real payoff of doing it this
way:

```
Ticket → GitHub PR (the change + reviewers) → saved preview (what would change)
   → policy check passed → approval (who approved, when, not the author)
   → apply log (GitHub) → activity log (AWS) → tamper-proof archive
```

So when an auditor asks *"prove this production change was reviewed, approved by someone other than the
author, and matches what's actually running,"* the answer is one PR link plus a report showing nothing
has drifted.
