# AWS Infrastructure Provisioning Platform

> Enterprise-scale Infrastructure-as-Code platform enabling DevOps and application teams to
> provision and manage AWS infrastructure consistently across **50+ Business Units (BUs)**,
> each with isolated **Dev / Staging / Prod** AWS accounts, using **Terraform + Terragrunt +
> GitHub Actions**.

This is a **design submission**. It contains architecture documentation, diagrams,
and illustrative (pseudocode-level) examples — not production-ready Terraform. The goal is to
communicate architecture decisions, trade-offs, and operational thinking.

---

## The Design

Shared code lives in a few common repos (the reusable building blocks, the pipelines, and the
account-setup automation), and each team gets its own small config repo. **Terragrunt** lets teams
reuse all the shared settings instead of copying them, so a team's config is just the handful of
things that are different for them. Every change goes through a pull request: **GitHub Actions** shows
a preview, a person approves it, and only then is it applied — and the pipeline logs in to AWS with a
keyless login, so there are no access keys to leak. A new team is set up by creating its three
accounts (Dev, Staging, Prod) automatically through **AWS Control Tower + Account Factory for
Terraform (AFT)**, already governed and pre-configured. To move a change up, the *same version that
worked in Dev* is promoted to Staging, then Prod, with stricter approvals at each step. On top of
that, the platform handles the day-to-day: spotting changes made outside the pipeline, allowing
emergency fixes safely, and keeping the shared building blocks up to date — and teams that don't know
Terraform can set up infrastructure from a catalog of ready-made templates.

---

## How the requirements map to this design

| Platform requirement | Where it's addressed |
|---|---|
| Multi-account AWS architecture | [architecture.md](docs/architecture.md), [security-model.md](docs/security-model.md) |
| Shared-nothing isolation between BUs | [architecture.md](docs/architecture.md) — state, network, account isolation |
| Self-service infrastructure provisioning | [self-service-model.md](docs/self-service-model.md) |
| Reusable infrastructure modules | [architecture.md](docs/architecture.md) — module strategy & versioning |
| Standardized CI/CD workflows | [deployment-workflow.md](docs/deployment-workflow.md) |
| Secure authentication & secret management | [security-model.md](docs/security-model.md) |
| Controlled emergency changes & drift management | [operational-model.md](docs/operational-model.md) |
| Enterprise-grade governance & scalability | [security-model.md](docs/security-model.md), [architecture.md](docs/architecture.md) |

## Coverage of the 16 design topics

| # | Topic | Document |
|---|---|---|
| 1 | Repository strategy | [architecture.md](docs/architecture.md#1-repository-strategy) |
| 2 | Repository structure | [examples/repository-layout.md](examples/repository-layout.md) |
| 3 | Terraform vs Terragrunt | [architecture.md](docs/architecture.md#3-terraform-vs-terragrunt) |
| 4 | Reusable module strategy | [architecture.md](docs/architecture.md#4-reusable-module-strategy) |
| 5 | Module versioning | [operational-model.md](docs/operational-model.md#1-module-lifecycle--versioning) |
| 6 | DRY across Business Units | [architecture.md](docs/architecture.md#6-avoiding-duplicate-code-across-teams) |
| 7 | DRY across environments | [architecture.md](docs/architecture.md#7-avoiding-duplicate-code-across-environments) |
| 8 | State management | [architecture.md](docs/architecture.md#8-state-management) |
| 9 | Secret management | [security-model.md](docs/security-model.md#managing-secrets) |
| 10 | GitHub Actions design | [deployment-workflow.md](docs/deployment-workflow.md) |
| 11 | AWS authentication | [security-model.md](docs/security-model.md#logging-in-to-aws-oidc) |
| 12 | Account provisioning | [operational-model.md](docs/operational-model.md#4-account-provisioning--bu-onboarding) |
| 13 | Deployment strategy | [deployment-workflow.md](docs/deployment-workflow.md#promotion-model) |
| 14 | Emergency changes | [operational-model.md](docs/operational-model.md#2-emergency-changes) |
| 15 | Drift detection | [operational-model.md](docs/operational-model.md#3-drift-detection--remediation) |
| 16 | Developer self-service | [self-service-model.md](docs/self-service-model.md) |

## Repository contents

```
README.md
/docs
  architecture.md          # Repo strategy, TF/Terragrunt design, modules, DRY
  deployment-workflow.md   # GitHub Actions, OIDC, PR flow, promotion model
  security-model.md        # OIDC/IAM auth, secrets, governance
  operational-model.md     # Module lifecycle, versioning, emergency changes, drift
  self-service-model.md     # Golden paths, blueprints, catalog, developer UX
  fintech-compliance.md    # Regulated-industry deltas (PCI/SOC2/SOX/GDPR)
  cost-management.md       # Cost estimation overview
/diagrams                  # all diagrams authored in draw.io (.drawio); docs embed .drawio.svg
  README.md                # diagram index + `make diagrams` export instructions
  platform-architecture.drawio   # high-level platform architecture
  repository-structure.drawio    # repo model
  deployment-flow.drawio         # PR → plan → apply → promote sequence
  oidc-auth.drawio               # OIDC auth + Dev/Staging/Prod role scoping
  self-service.drawio            # self-service abstraction layers + flow
  emergency-change.drawio        # controlled emergency change + SLA reconciliation
  account-onboarding.drawio      # new Business Unit onboarding via Control Tower + AFT
/examples
  repository-layout.md     #  GitHub repo layout
  terragrunt-layout.md     #  Terragrunt folder hierarchy + snippets
```

> **Diagrams:** all diagrams are authored in **draw.io** under [diagrams/](diagrams/). The docs embed
> editable SVGs (`*.drawio.svg`) that render inline on GitHub and re-open in draw.io for editing.

## Walkthrough order (suggested for the 30-min session)

1. **[architecture.md](docs/architecture.md)** — how everything is laid out: the repos, the folder structure, the reusable modules, and where Terraform state lives.
2. **[deployment-workflow.md](docs/deployment-workflow.md)** — how a change goes from a pull request all the way to production.
3. **[security-model.md](docs/security-model.md)** — how we log in to AWS without stored keys, who can do what, where secrets live, and the safety rules.
4. **[operational-model.md](docs/operational-model.md)** — running it day to day: spotting drift, handling emergencies, versioning modules, and adding new teams.
5. **[self-service-model.md](docs/self-service-model.md)** — how app teams get infrastructure without writing Terraform.
6. **[fintech-compliance.md](docs/fintech-compliance.md)** — what changes when the company is in a regulated industry like finance.
7. **[cost-management.md](docs/cost-management.md)** — what drives the cost and how we keep it under control as more teams join.

## Key decisions at a glance

| Decision | Choice | Why |
|---|---|---|
| Repository strategy | **Hybrid** | Share common code once, but give each team its own repo — so a mistake can't hit everyone, and we don't end up with hundreds of scattered repos |
| TF orchestration | **Terragrunt** | Write the backend, provider, and shared settings once instead of copying them into 150+ places |
| Module sourcing | **Wrapper modules** over official/community | We wrap trusted community modules and bake in our own safe defaults, so teams get well-maintained code that still follows our standards |
| CI/CD engine | **GitHub Actions + reusable workflows** | Asked for in the brief; nothing to run or maintain ourselves; connects to AWS without stored keys |
| AWS auth | **OIDC federation** | No access keys to store or leak; each environment can only reach its own account |
| State | **S3 + native lockfile / DynamoDB**, one state file per component per env | Each piece of infrastructure has its own state, so a change to one thing can't accidentally break another |
| Promotion | **Trunk-based, version-pin promotion** | The exact version tested in Dev is what moves to Staging then Prod — no surprises. Separate branches per environment drift apart, so we avoid them |
| Account vending | **Control Tower + AFT** | New accounts are created from code with governance built in, instead of set up by hand |
| Scaling aid | **Terragrunt change detection (+ optional Terramate)** | Only check the parts that actually changed, so it stays fast even with many teams |

