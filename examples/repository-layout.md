# Repository Layout (Hybrid model)

Concrete GitHub layout for the recommended **hybrid** repository strategy. See
[architecture.md](../docs/architecture.md#1-repository-strategy) for the rationale.

```
ORG: github.com/xyz-org
│
├── terraform-modules/                 # SHARED — versioned module library (semver tags)
│   ├── common/                        #   foundational / baseline infra
│   │   ├── vpc/
│   │   ├── transit-gateway/
│   │   ├── route53/
│   │   ├── cloudwatch-baseline/
│   │   ├── guardduty/
│   │   ├── security-hub/
│   │   ├── iam-baseline/
│   │   └── kms/
│   ├── app/                           #   application infra (wrapper modules)
│   │   ├── ecs-service/
│   │   ├── lambda/
│   │   ├── api-gateway/
│   │   ├── sqs/
│   │   ├── sns/
│   │   ├── rds/
│   │   ├── dynamodb/
│   │   └── s3/
│   ├── blueprints/                    #   golden paths composing several modules
│   │   └── containerized-api/         #   ECS + ALB + RDS + SQS + alarms
│   └── CHANGELOG.md
│   # Owner: Platform Engineering (CODEOWNERS). Released as vMAJOR.MINOR.PATCH tags.
│
├── github-workflows/                  # SHARED — reusable CI/CD workflows (tagged @vN)
│   └── .github/workflows/
│       ├── terragrunt-plan.yml
│       ├── terragrunt-apply.yml
│       └── drift-detect.yml
│   # Owner: Platform Engineering.
│
├── account-factory/                   # SHARED — Control Tower + AFT (account-as-code)
│   ├── aft-account-requests/          #   one file per account vended
│   ├── aft-global-customizations/     #   baseline applied to EVERY account
│   ├── aft-account-customizations/    #   per-account/OU specifics
│   └── README.md
│   # Owner: Platform / Cloud Foundations (tight control — creates accounts).
│
├── live-bu-a/                         # PER-BU — Terragrunt live config (one repo per BU)
│   ├── root.hcl
│   ├── _envcommon/
│   ├── dev/  staging/  prod/
│   └── .github/workflows/deploy.yml   #   thin caller → github-workflows reusable wf
│   # Owner: BU-A DevOps team. Prod merges require platform + BU approval.
│
├── live-bu-b/   …                     # one live repo per Business Unit (scales to 50+)
│
├── platform-catalog/                  # SELF-SERVICE — Backstage / Service Catalog templates
│   └── templates/                     #   scaffolder templates → generate live config PRs
│   # Owner: Platform Engineering + DevEx.
│
└── platform-docs/ (this repo)         # design docs, diagrams, ADRs
```

## Why split this way

| Repo | Changes… | Blast radius | Access |
|---|---|---|---|
| `terraform-modules` | rarely, deliberately | high if wrong → so heavily reviewed + tested + versioned | platform only |
| `github-workflows` | rarely | high → versioned, pinned by consumers | platform only |
| `account-factory` | on onboarding | creates accounts → tightest control | platform only |
| `live-bu-*` | constantly | **isolated to one BU** (shared-nothing) | that BU's team |
| `platform-catalog` | occasionally | self-service surface | platform + DevEx |

## Promotion across repos

- A module change → PR in `terraform-modules` → tests/policy → **new semver tag**.
- BUs adopt via **Renovate PRs** bumping `?ref=` in their `live` repo → normal plan/review/apply.
- Releasing a module **does not** force any BU to upgrade — each BU controls its own pins.
