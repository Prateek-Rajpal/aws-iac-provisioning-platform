# Developer Self-Service Model

This doc covers Topic 16. The platform is used by three kinds of people with very different Terraform
knowledge. The goal: **app teams should be able to set up their own infrastructure without being
Terraform experts.**

---

## Who uses the platform, and how

| Who | Knows Terraform? | What they use |
|---|---|---|
| **Platform Engineers** | A lot | Build the modules, pipelines, rules, and account setup |
| **DevOps Engineers** | Some | Write and own their team's config |
| **Software Engineers** | Little or none | A **catalog** — fill in a short form, not code |

The idea is **easy by default, powerful when needed**: simple things are trivial (use the catalog),
harder things are still possible (drop down to writing config directly), and nothing is locked away.

---

## How the complexity is hidden

Three levels, from simplest to most hands-on:

### Level 1 — The catalog (for software engineers)
A developer asks for infrastructure by filling in a **short form** (no code). This can be a
self-service portal (like Backstage), a GitHub issue form that triggers automation, or AWS Service
Catalog. The developer answers plain questions; the platform turns those into a correct, locked-down,
guardrailed setup behind the scenes.

```yaml
# What a developer fills in (a form) — NOT Terraform
service: payments-api
infra:
  database:        # → becomes a database with production-safe defaults
    engine: postgres
    size: medium   # the platform picks the real machine size; no raw AWS knobs
  queue:           # → becomes a message queue
    name: payment-events
  bucket:          # → becomes a storage bucket, encryption + versioning forced on
    name: payment-receipts
```

### Level 2 — Ready-made blueprints (for DevOps engineers)
Pre-built templates for common setups (e.g. "a containerized API = service + load balancer + database
+ queue + alarms"). A team copies a blueprint, fills in a few values, and ships. The blueprint wires
together the standard building blocks with sensible defaults.

### Level 3 — Writing config directly (for platform / advanced DevOps)
Full freedom to combine any building block — the escape hatch for anything the catalog and blueprints
don't cover.

---

## How the catalog, blueprints, and modules fit together

```
Catalog form                           ← what the developer fills in (no code)
        │ creates
        ▼
Ready-made blueprint                    ← wires building blocks together with defaults
        │ uses
        ▼
Our building blocks (versioned)         ← safe defaults + guardrails built in
        │ wrap
        ▼
The actual AWS resources
```

Each layer makes more decisions *for* the developer, so the person at the top makes about 3 choices
instead of 80. The safety rules (encryption, labels, backups, nothing public) are built into the
building blocks and checked by the pipeline — so **even self-service infrastructure is safe and
compliant automatically.**

---

## What a developer actually does

![Self-service request flow](../diagrams/self-service.drawio.svg)

> 📐 Edit: [self-service.drawio](../diagrams/self-service.drawio)

The developer never writes the plumbing (state setup, permissions, AWS connection details). The
platform generates the correct, guardrailed config for them, and the **same pull-request → preview →
promote** pipeline applies it. They get a reviewed change and a full audit trail — without learning
Terraform.

---

## Example: "I need a storage bucket and a queue"

**What the developer does** — opens the catalog, picks *Storage Bucket* and *Queue*, names them,
chooses the `dev` environment, and submits.

**What the platform generates for them** (correct, version-pinned, guardrailed):

```hcl
# live-bu-a/dev/receipts-bucket/terragrunt.hcl   (generated)
include "root" { path = find_in_parent_folders("root.hcl") }
terraform { source = "git::...//s3?ref=v2.1.0" }
inputs = {
  bucket_name = "bu-a-dev-payment-receipts"
  # versioning, encryption, block-public-access: forced ON automatically
}
```

```hcl
# live-bu-a/dev/payment-events-queue/terragrunt.hcl   (generated)
include "root" { path = find_in_parent_folders("root.hcl") }
terraform { source = "git::...//sqs?ref=v1.2.0" }
inputs = { queue_name = "bu-a-dev-payment-events" }
```

The developer reviews the auto-generated preview, gets one approval, and merges. The infrastructure is
live in Dev within minutes — encrypted, labeled, and following all the rules — with zero hand-written
Terraform.
