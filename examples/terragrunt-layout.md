# Terragrunt Layout & DRY Hierarchy

Concrete folder structure and snippets for a single BU's `live` repo, showing how DRY is achieved
across BUs and environments. Rationale in
[architecture.md](../docs/architecture.md#3-terraform-vs-terragrunt).

## Folder hierarchy (one `live-bu-a` repo)

```
live-bu-a/
├── root.hcl                       # backend + provider generation for the whole BU
├── org.hcl                        # org-wide constants (org id, log-archive acct, tags) — sourced from shared
├── _envcommon/                    # per-component config common to ALL envs (DRY across envs)
│   ├── vpc.hcl
│   ├── rds.hcl
│   ├── ecs-service.hcl
│   └── s3.hcl
│
├── dev/
│   ├── env.hcl                    # account_id, region, env=dev, cidr, oidc role  (= one account)
│   ├── vpc/terragrunt.hcl
│   ├── rds/terragrunt.hcl
│   └── ecs-api/terragrunt.hcl
├── staging/
│   ├── env.hcl
│   ├── vpc/terragrunt.hcl
│   ├── rds/terragrunt.hcl
│   └── ecs-api/terragrunt.hcl
└── prod/
    ├── env.hcl
    ├── vpc/terragrunt.hcl
    ├── rds/terragrunt.hcl
    └── ecs-api/terragrunt.hcl
```

**Inheritance chain (deep-merged):** `org.hcl` → `root.hcl` → `_envcommon/<comp>.hcl` →
`<env>/env.hcl` → `<env>/<comp>/terragrunt.hcl`. The leaf declares only genuine deltas.

---

## `root.hcl` — backend + provider generated once for the whole BU

```hcl
locals {
  env_vars     = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  org_vars     = read_terragrunt_config(find_in_parent_folders("org.hcl"))
  account_id   = local.env_vars.locals.account_id
  region       = local.env_vars.locals.region
  env          = local.env_vars.locals.env
}

# State backend — one bucket per account, key derived from folder path
remote_state {
  backend  = "s3"
  generate = { path = "backend.tf", if_exists = "overwrite_terragrunt" }
  config = {
    bucket       = "tf-state-bu-a-${local.env}-${local.account_id}"
    key          = "${path_relative_to_include()}/terraform.tfstate"
    region       = local.region
    encrypt      = true
    kms_key_id   = local.env_vars.locals.state_kms_key_arn
    use_lockfile = true     # native S3 locking (TF >= 1.10); else dynamodb_table = "tf-locks"
  }
}

# Provider generated into every stack — assumes the env's OIDC role
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region}"
  assume_role { role_arn = "arn:aws:iam::${local.account_id}:role/gha-apply-role" }
  default_tags { tags = ${jsonencode(local.org_vars.locals.common_tags)} }
}
EOF
}
```

## `dev/env.hcl` — the only place account facts live (one env = one account)

```hcl
locals {
  env               = "dev"
  account_id        = "111111111111"
  region            = "eu-west-1"
  vpc_cidr          = "10.10.0.0/16"
  state_kms_key_arn = "arn:aws:kms:eu-west-1:111111111111:key/abc"
}
```

## `_envcommon/rds.hcl` — RDS config identical across all envs (defined ONCE)

```hcl
locals {
  module_version = "v1.3.0"   # promote by bumping this / overriding per env
}
terraform { source = "git::git@github.com:xyz-org/terraform-modules.git//app/rds?ref=${local.module_version}" }

inputs = {
  engine                 = "postgres"
  engine_version         = "15"
  port                   = 5432
  backup_retention_days  = 7
  storage_encrypted      = true       # guardrail
}
```

## `prod/rds/terragrunt.hcl` — leaf declares only prod deltas

```hcl
include "root" { path = find_in_parent_folders("root.hcl") }
include "envcommon" {
  path   = "${dirname(find_in_parent_folders("root.hcl"))}/_envcommon/rds.hcl"
  expose = true
}

# (optional) promote a specific version for prod, independent of dev
terraform { source = "git::git@github.com:xyz-org/terraform-modules.git//app/rds?ref=v1.3.0" }

# Wire to the VPC stack's outputs instead of one giant state file
dependency "vpc" { config_path = "../vpc" }

inputs = {
  subnet_ids          = dependency.vpc.outputs.private_subnet_ids
  instance_class      = "db.r6g.2xlarge"   # prod-only
  multi_az            = true               # prod-only
  deletion_protection = true               # prod-only
}
```

Compare to `dev/rds/terragrunt.hcl`, which overrides only:

```hcl
inputs = {
  subnet_ids     = dependency.vpc.outputs.private_subnet_ids
  instance_class = "db.t4g.medium"   # small + single-AZ in dev
  multi_az       = false
}
```

---

## DRY summary

| Concern | Defined once in… | Overridden in… |
|---|---|---|
| Backend / state key | `root.hcl` | never (path-derived) |
| Provider / assume-role / tags | `root.hcl` + `org.hcl` | never |
| Account ID / region / CIDR | `<env>/env.hcl` | per env (one account each) |
| Component defaults (engine, ports, backups) | `_envcommon/<comp>.hcl` | rarely |
| Sizing / HA / flags | — | `<env>/<comp>/terragrunt.hcl` (the only real delta) |
| Module version | `_envcommon` or per-env leaf | bumped to promote Dev→Staging→Prod |

**Running it:** `terragrunt run --all plan` (with change detection) plans only affected stacks; the
`dependency` graph orders VPC before RDS automatically. No giant shared state, no copy-paste.
