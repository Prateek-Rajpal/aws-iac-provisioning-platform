# Architecture

This document explains how the platform is put together: how we organize the code repositories,
how we use Terraform and Terragrunt together, how we build reusable building blocks (modules), how we
avoid copy-pasting the same code over and over, and where Terraform keeps track of what it has built.

> A few ground rules to keep in mind: each environment (Dev, Staging, Prod) is its own AWS account;
> teams are kept separate from each other; the setup is nearly the same in every environment; and it
> all has to work for **50+ Business Units** (roughly 150+ AWS accounts).

---

## 0. Multi-Account Landing Zone

Before any team builds anything, we set up the overall "home" for all the AWS accounts — this is
called the **landing zone**. The idea: **every team's accounts come pre-built with the same security,
logging, and networking already in place**, so no team has to set that up themselves (or forget to).

Each Business Unit gets its own Dev / Staging / Prod accounts for running their apps. On top of those,
the organization has a few **shared accounts** that are set up once and used by everyone:

![Multi-account landing zone](../diagrams/platform-architecture.drawio.svg)

> 📐 Edit: [platform-architecture.drawio](../diagrams/platform-architecture.drawio)

**How to read this diagram (top to bottom):**

- **Top box — GitHub.** This is where all the code lives. On the left are the **shared repos** owned
  by the platform team (the reusable modules, the CI pipelines, and the account-setup automation). On
  the right are the **per-team repos** (`live-bu-a`, `live-bu-b`, …) — one per Business Unit, holding
  just that team's config.
- **Dotted arrows inside GitHub** show the shared repos being *used by* each team's repo: teams pull
  in the modules (pinned to a version) and call the shared pipelines, rather than copying them.
- **Green arrows going down** are the pipelines **logging in to AWS** to build infrastructure. They
  use OIDC (a keyless login), and each team's pipeline can only reach **its own** accounts — never
  another team's.
- **`account-factory` → org** is the automation that **creates new accounts** and pre-installs the
  standard baseline (the yellow arrow).
- **Bottom box — the AWS Organization**, run by Control Tower. The top row is the handful of
  **shared accounts** (explained in the table below). Beneath it, each **Business Unit** has its own
  Dev / Staging / Prod accounts, fully separated from every other unit.
- **Dashed arrows from the shared accounts** show the org-wide rules (guardrails) and the central
  network being applied down to every team's accounts.

| Shared account | What it's for |
|---|---|
| **Management** | The "root" account that owns the whole org and sets the org-wide rules. Almost nothing runs here; it's kept locked down. |
| **Log Archive** | One central place where all logs are stored and **can't be edited or deleted** — the evidence trail for audits. |
| **Audit / Security** | Where the security team watches for threats across every account from one spot. |
| **Network Hub** | The central networking point. Teams connect through here instead of wiring every account to every other account. |
| **Shared Services** | Shared building blocks everyone reuses — container image registry, base machine images, the Terraform module copy. |

A team's own accounts only run their apps. **Teams are isolated from each other by default** — if two
teams need to talk, that connection is set up on purpose through the Network Hub, never automatically
(and in regulated industries it's blocked unless explicitly approved — see
[fintech-compliance.md](fintech-compliance.md)).

---

## 0.5 How it scales — same effort for team #2 or team #51

The main idea behind every decision in this doc: **adding the 51st team should take about the same
effort as adding the 2nd.** If something gets harder the more teams we add, we treat that as a problem
to fix. Here's how we keep the effort flat — with the easy-but-wrong way next to what we actually do:

| What could get hard | Wrong way | What we do instead | Details |
|---|---|---|---|
| **Reusing code** | Copy the Terraform into every team | One shared set of versioned modules everyone reuses | [§1](#1-repository-strategy), [§4](#4-reusable-module-strategy) |
| **Repeating config** | Hand-write it for every team and environment | Define it once and let teams inherit it (team #51 ≈ a few lines) | [§6](#6-avoiding-duplicate-code-across-teams), [§7](#7-avoiding-duplicate-code-across-environments) |
| **Creating accounts** | Click them together by hand | Create them from code, pre-set-up, via Control Tower + AFT | [operational-model §4](operational-model.md#4-account-provisioning--bu-onboarding) |
| **CI/CD pipelines** | A separate pipeline per team | ~3 shared pipelines everyone calls | [deployment-workflow](deployment-workflow.md) |
| **CI run time** | Re-check everything on every change | Only check the parts that actually changed | [deployment-workflow](deployment-workflow.md#promotion-model) |
| **Limiting damage / fast checks** | One huge state file | Separate state per part, so changes stay small and quick | [§8](#8-state-management) |
| **Servers to run CI** | Run and maintain our own build servers | No servers — GitHub logs in to AWS directly | [security-model](security-model.md#logging-in-to-aws-oidc) |
| **Cost** | Grows with every team | Stays roughly flat; each team's bill is its own | [cost-management](cost-management.md) |

**Bottom line:** adding a team takes **hours, whether it's team #2 or #51** — they inherit all the
shared setup, security, and pipelines, and the only real cost is whatever that team chooses to run.
That's what "works for 50+ teams" actually means here.

---

## 1. Repository Strategy

### Options considered

| | Option A — One big repo | Option B — Many repos | Option C — Hybrid ✅ |
|---|---|---|---|
| **Layout** | Everything (modules + every team's config + CI) in a single repo | Everything split into its own repo | Shared things (modules, CI, account setup) in shared repos; each team gets its own config repo |
| **Good** | Easy to change everything at once; one place to look | Teams are well separated; a mistake stays local | Reuse shared code **and** keep teams independent; one CI standard; clean per-team access |
| **Bad** | One bad change can affect everyone; CI gets slow; hard to scale to 50+ teams | Same module copied everywhere, versions drift apart, no single standard | A few more repos to set up; needs discipline on versioning |
| **Works for 50+ teams?** | ❌ Not really | ⚠️ Too many repos, lots of duplication | ✅ Yes |
| **Who owns what** | Unclear — everyone shares one repo | Clear, but siloed | **Clear**: platform team owns the shared repos; each team owns its own config |
| **Releasing changes** | One shared pipeline, everyone waits | Inconsistent from repo to repo | Modules get version numbers; teams pick which version to use |

### Recommendation: **Hybrid (Option C)**

Keep the things that **rarely change and are shared** (modules, pipelines, account setup) separate
from the things that **change often and belong to one team** (that team's environment config). This
is the only option that gives us both: **reuse** (one networking module, not 50 copies) and
**separation** (one team can't break another team's repo, state, or pipeline).

```
┌────────────────────────────┐   referenced by, version-pinned
│ terraform-modules  (shared) │◄─────────────────────────────┐
│  versioned module library   │                               │
└────────────────────────────┘                               │
┌────────────────────────────┐   called by                   │
│ github-workflows   (shared) │◄──────────────────────┐       │
│  reusable CI/CD workflows   │                        │       │
└────────────────────────────┘                        │       │
┌────────────────────────────┐                  ┌──────┴───────┴─────┐
│ account-factory   (shared)  │  vends accounts  │ live-bu-a          │  one live repo
│  Control Tower + AFT        │─────────────────►│ live-bu-b          │  per Business Unit
└────────────────────────────┘                  │ live-bu-c ...       │  (Terragrunt config)
                                                 └────────────────────┘
```

**Ownership model**

| Repo | Owner | Who can merge |
|---|---|---|
| `terraform-modules` | Platform Engineering | Platform team (CODEOWNERS), PR + review |
| `github-workflows` | Platform Engineering | Platform team |
| `account-factory` | Platform / Cloud Foundations | Platform team, tight control (creates accounts) |
| `live-bu-<x>` | That BU's DevOps team | BU team for Dev/Staging; **platform + BU approval for Prod** |

**Releasing changes:** each module gets a version number (like `v1.4.0`); a team's config points at a
specific version. Moving up = changing that version number. So releasing a new module and a team
actually adopting it are two separate steps — each team upgrades when they're ready, not all at once.

> See [examples/repository-layout.md](../examples/repository-layout.md) for the concrete layout.

---

## 3. Terraform vs Terragrunt

### Why we need Terragrunt

If we use plain Terraform across 150+ separate setups, we end up copy-pasting the same three things
into every single one: **where to store state, which AWS account/region to use, and most of the input
settings.** Across 50 teams × 3 environments × several components, that's thousands of nearly-identical
copies — easy to get wrong, painful to keep consistent.

Terragrunt exists to solve exactly this — write each of those once and reuse it everywhere:

| Problem with plain Terraform at scale | How Terragrunt fixes it |
|---|---|
| The "where to store state" block repeated everywhere | Written once at the top, auto-inserted into each setup |
| The "which account/region" block repeated everywhere | Written once and inherited |
| The same settings duplicated across environments | Defined once and merged in; each environment overrides only what's different |
| Account IDs / regions hard-coded in every setup | Pulled automatically from small config files |
| Running 150 setups by hand | One command runs them all, in the right order, skipping unchanged ones |

**The key split:** **modules** (the shared building blocks) contain *the actual infrastructure code*;
**a team's config** contains only *the thin wiring* — which module + version to use, and the few
settings that are different here. A team's config contains **no infrastructure code of its own**.

### How DRY is achieved (inheritance)

```
live-bu-a/
  root.hcl                     # remote_state + provider generation (whole BU)
  _envcommon/
    rds.hcl                    # inputs common to RDS in ALL envs of this BU
  dev/
    env.hcl                    # env-level vars: account_id, env=dev, cidr...
    rds/terragrunt.hcl         # include root + _envcommon/rds; override size only
  staging/
    env.hcl
    rds/terragrunt.hcl
  prod/
    env.hcl
    rds/terragrunt.hcl
```

A leaf `terragrunt.hcl` is tiny:

```hcl
# live-bu-a/prod/rds/terragrunt.hcl
include "root"     { path = find_in_parent_folders("root.hcl") }
include "envcommon" {
  path   = "${dirname(find_in_parent_folders("root.hcl"))}/_envcommon/rds.hcl"
  expose = true
}

terraform {
  source = "git::git@github.com:org/terraform-modules.git//rds?ref=v1.3.0"
}

# Only what's different in prod:
inputs = {
  instance_class      = "db.r6g.2xlarge"
  multi_az            = true
  deletion_protection = true
}
```

- **Per-account details** live in one `env.hcl` file per environment (account ID, region, login role,
  network range) — one file per account.
- **Environment differences** are just the few overrides in `inputs` (sizes, counts, on/off flags).
  Everything else is inherited from the shared parent files.

> Full hierarchy + snippets: [examples/terragrunt-layout.md](../examples/terragrunt-layout.md).

---

## 4. Reusable Module Strategy

### Two kinds of modules

**Foundation modules** — the platform team puts these into every account automatically as a baseline:
networking (`vpc`, `transit-gateway`, `route53`), monitoring/logging (`cloudwatch-baseline`,
`logging`), security (`guardduty`, `security-hub`, `iam-baseline`, `kms`).

**Application modules** — what app teams use to run their software: `ecs-service`, `lambda`,
`api-gateway`, `sqs`, `sns`, `rds`, `dynamodb`, `s3`.

### Build our own, use public ones, fork them, or wrap them?

| Approach | When we use it | The trade-off |
|---|---|---|
| Build from scratch | Only when there's no good public module (e.g. our own "standard app service" with our logging/security built in) | Full control, but we have to maintain it |
| Use a public module directly | ❌ Avoided | Good code, but it exposes 100+ settings → no safe defaults, no consistency |
| Fork a public module | Only as a last resort | We then have to keep the fork up to date forever |
| **Wrap a public module** ✅ | **Our default** | We put a thin layer around a trusted public module, lock its version, set safe defaults, force encryption/tags, and expose only the few settings teams need |

### Recommendation: **wrap trusted public modules**

```hcl
# terraform-modules/rds/main.tf  (our wrapper)
module "rds" {
  source  = "terraform-aws-modules/rds/aws"
  version = "6.5.0"                 # we pin & vet upstream

  # safe org defaults — caller can't forget these
  storage_encrypted   = true
  kms_key_id          = var.kms_key_arn
  deletion_protection = var.env == "prod" ? true : var.deletion_protection
  ...
}
```

**Why:** we get well-maintained, battle-tested public code, but everyone who uses it automatically
gets **our** safe defaults (encryption, tags, backups) and a **short, simple list of settings** (about
5, not 80). That's what makes it safe for app teams to use without deep Terraform knowledge. Every
module is automatically tested and scanned before it gets a version number.

---

## 6. Avoiding duplicate code across teams

Every team needs the same basics: networking, logging, monitoring, and security. We avoid copy-pasting
that for each team using **three layers**:

1. **Shared modules** — the basics are *one* set of versioned building blocks, not copied per team.
2. **A standard baseline applied to every account** — a ready-made set (networking + logging +
   security) that every team gets, changing only its own network range and account. Even better, this
   baseline is applied **automatically when the account is first created**, so a new team has it before
   anyone writes a line of config.
3. **Inherited settings** — shared values live in parent files; teams inherit them and override only
   what's different. Org-wide values (like common tags) are defined in exactly one place.

**Result:** a new team's baseline is a few lines of overrides, not thousands of lines of copied code.

---

## 7. Avoiding duplicate code across environments

Within a team, Dev/Staging/Prod are *mostly the same*. We avoid duplication by defining the shared
part once and layering only the differences on top:

- **`_envcommon/<component>.hcl`** — everything that's the same across all environments.
- **`<env>/env.hcl`** — the per-account facts (account ID, region, network range, login role).
- **`<env>/<component>/terragrunt.hcl`** — only the real differences (bigger size in Prod, more
  copies, high-availability on, delete-protection on, etc.).

```
            _envcommon/rds.hcl   ← engine, port, backup window, tags  (defined ONCE)
                   ▲
     ┌─────────────┼─────────────┐
 dev/rds        staging/rds      prod/rds
 small,         medium,          large, multi_az=true,
 single-AZ      single-AZ        deletion_protection=true
```

**How settings are managed:** not scattered across many files. They flow down a chain — org → team →
environment → component — and get merged together automatically. Each setup only states what's unique
to it. So "change the database backup time everywhere" is a one-line edit in a single shared file.

---

## 8. State Management

Terraform keeps a "state file" — a record of everything it has built. That file is sensitive and must
be protected.

### Where state is stored

- **In S3** — one storage bucket **per account/environment** (not one shared bucket), so one team
  physically can't read another team's state. It's encrypted, kept private, version-history is on, and
  only that environment's login role can touch it.
- **Locking** (stops two people changing the same thing at once): Terraform now does this with a
  built-in lockfile, so we no longer need a separate database. (A DynamoDB lock table is the older,
  well-understood alternative if you're on an earlier Terraform version.)

Terragrunt fills in these storage settings automatically for each setup, based on its folder location:

```hcl
# root.hcl
remote_state {
  backend = "s3"
  generate = { path = "backend.tf", if_exists = "overwrite_terragrunt" }
  config = {
    bucket         = "tf-state-${local.bu}-${local.env}-${local.account_id}"
    key            = "${path_relative_to_include()}/terraform.tfstate"  # path-derived
    region         = local.region
    encrypt        = true
    kms_key_id     = local.state_kms_key_arn
    use_lockfile   = true     # native locking; or dynamodb_table = "tf-locks"
  }
}
```

### How we split state — one file per component, per environment

| How much per state file | Verdict |
|---|---|
| Everything in one big file per environment | ❌ One mistake can affect everything; slow; people block each other |
| One file per component, per environment ✅ | Damage stays small, checks are fast, people work in parallel, clear ownership |
| One file per individual resource | ❌ Too fragmented; wiring them together gets painful |

So each component has its **own** state file. When one component needs a value from another (e.g. the
database needs the network's subnet IDs), it reads that value directly — no giant shared file.

**Group the files by risk**, not just by resource — the most useful grouping is
**network / security / data / compute**:

```
tf-state-bu-a-prod-<acct>/
  network/terraform.tfstate     # VPC, subnets, TGW attach, Route53     (changes rarely)
  security/terraform.tfstate    # IAM baseline, KMS, GuardDuty, Config   (changes rarely)
  data/terraform.tfstate        # RDS, DynamoDB, S3   ← highest risk, guarded
  compute/terraform.tfstate     # ECS, Lambda, API GW ← changes often
```

**Why this matters:** the `data` group (databases) changes rarely and is the riskiest. Keeping it in
its own file means a routine app deploy can **never accidentally touch a database**. Separating the
state separates the risk.

**Do we copy state between environments? No — on purpose.** State is never copied from Dev to Prod
(that would drag Dev's resource IDs into Prod). What moves up is the **module version and config**,
not the state. Each environment builds its own state from the same proven version.

### Separation summary (teams don't share anything)

- **Accounts:** one account per environment — a hard boundary enforced by AWS.
- **State:** separate storage per account, separate file per component.
- **Network:** each team has its own network; teams only connect on purpose (and in regulated
  industries, not at all unless approved — see [fintech-compliance.md](fintech-compliance.md)).
- **Logins:** each environment has its own login role; a Dev pipeline cannot log in to Prod
  (see [security-model.md](security-model.md)).

---

## Tagging standard

Every resource the platform creates carries the same set of tags. We settled on this early because
without it you end up unable to answer basic questions later — who owns this thing, which team's bill
does it belong on, can I safely delete it. Tags are how we answer those without guessing.

Here's the set every resource gets:

| Tag | What it's for | Example |
|---|---|---|
| `owner` | Who to contact if it breaks | `payments-team` |
| `business-unit` | Which team it belongs to | `bu-a` |
| `environment` | Dev, Staging, or Prod | `prod` |
| `cost-center` | The code we charge spend back to | `cc-4412` |
| `data-classification` | How sensitive the data is | `confidential` |
| `managed-by` | What created it (so manual resources stand out) | `terraform` |

Two things make this actually hold up in practice rather than being a wiki page nobody follows:

- **Tags are applied automatically.** The Terragrunt setup adds them to the provider's `default_tags`,
  so they land on every resource without anyone remembering to type them. A team can't forget to tag
  something, because they never tag anything by hand.
- **Missing or wrong tags block the merge.** The policy check in the pipeline fails if a required tag
  is absent or has a value outside the allowed list, so non-compliant resources never get applied.

The payoff shows up in three different places: finance can split the bill per team by `cost-center`
(see [cost-management.md](cost-management.md)), on-call can find an owner the moment something breaks,
and auditors can filter by `data-classification` to prove sensitive data is handled correctly. One
small convention, applied everywhere, that several teams lean on.
