# Security Model

This doc covers three things: how the pipeline logs in to AWS (Topic 11), how we handle secrets like
passwords and API keys (Topic 9), and the rules that keep everything safe (governance, Topic 13).
Extra hardening for regulated industries is in [fintech-compliance.md](fintech-compliance.md).

---

## Logging in to AWS (OIDC)

### The principle: no stored passwords or keys

The pipeline (GitHub Actions) logs in to AWS using **OIDC** — a keyless login. GitHub proves who it is,
AWS trusts that proof, and AWS hands back **temporary credentials** (they expire in about an hour) for
a specific, limited role. There are **no AWS access keys stored in GitHub** — so there's nothing to
leak, rotate, or steal. This removes the single riskiest kind of secret.

### How it works

![OIDC authentication and role scoping](../diagrams/oidc-auth.drawio.svg)

> 📐 Edit: [oidc-auth.drawio](../diagrams/oidc-auth.drawio)

### Two roles per account: one to look, one to change

Each AWS account has **two** login roles the pipeline can use:

| Role | What it can do | Used when |
|---|---|---|
| `gha-plan-role` | **Read-only** (just enough to preview changes) | On a pull request, to show what *would* change |
| `gha-apply-role` | Can make changes, limited to that environment | After merge, to actually apply the change |

So a pull request **can't change anything** — it can only read to produce a preview.

### How each role decides who's allowed in

Each role checks **proof details from the login** before letting the pipeline in, so a Dev pipeline
literally cannot log in to a Staging or Prod role:

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<acct>:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
      "token.actions.githubusercontent.com:sub":
        "repo:org/live-bu-a:environment:prod"   // prod role: ONLY the prod environment
    }
  }
}
```

### How Dev / Staging / Prod are kept apart

| Layer | How it's separated |
|---|---|
| Account | One AWS account per environment — a hard boundary |
| Role | Each account's roles only trust their *own* repo + environment |
| Branch | The Prod role also requires the change to come from the `main` branch |
| Approval gate | The Prod login isn't even issued until a human approves |
| Permission | Separate look-only vs make-changes roles |

The result: a Dev pipeline run can never produce a login that the Prod role will accept. The
separation is **enforced by the system**, not just a rule people are asked to follow.

---

## Managing Secrets

> The best secret is one that doesn't exist. So we first **get rid of** as many secrets as we can,
> then carefully manage whatever's left.

### Four kinds of secrets, four ways to handle them

| Kind | Example | Where it lives | How we handle it |
|---|---|---|---|
| Pipeline → AWS login | the pipeline reaching AWS | **Nowhere** (removed entirely) | Keyless OIDC login, expires fast |
| Secrets Terraform needs | a third-party API token | Secrets Manager / Parameter Store | Read at run time, never written in code |
| Secrets Terraform creates | a database password | Terraform makes it → stores it | Auto-generated, not chosen by a person |
| Secrets the app uses | database login the app reads | Secrets Manager / Vault | The app fetches it itself at startup |

### The rules

1. **Terraform never has a secret written into its code** — no passwords in files or Git. It reads
   them at run time instead:
   ```hcl
   data "aws_secretsmanager_secret_version" "api" { secret_id = "bu-a/prod/stripe-api-key" }
   ```
2. **Terraform generates the secrets it owns** (like a database password) and stores them safely,
   instead of a person picking one:
   ```hcl
   resource "random_password" "db" { length = 32 }
   resource "aws_secretsmanager_secret_version" "db" {
     secret_id     = aws_secretsmanager_secret.db.id
     secret_string = random_password.db.result
   }
   ```
3. **The state file is sensitive** (generated secrets end up in it), so it's encrypted and locked down
   to only that environment's login role.
4. **Apps fetch their own secrets** at startup — the deploy pipeline never sees the app's secrets,
   which keeps responsibilities cleanly separated.

### Which tool to use

| Tool | Use it for | Why |
|---|---|---|
| **AWS Secrets Manager** ✅ default | passwords, API keys, anything that needs regular rotation | Rotates automatically, encrypted, integrates with AWS services |
| **Parameter Store** ✅ default | config and lower-sensitivity values, in bulk | Cheaper; still encrypted |
| **HashiCorp Vault** (regulated / multi-cloud) | short-lived database logins created on demand | Strongest option, but you have to run it yourself |

### Keeping secrets fresh (rotation)

- **Secrets Manager** rotates database passwords automatically (e.g. every 30/60/90 days) — no human
  involved.
- **Vault** can create a fresh login for each use that expires on its own — so no long-lived secret
  ever exists.
- **OIDC logins** already expire within minutes.
- **Encryption keys** rotate automatically once a year.

### Where secrets come from, in short

- Pipeline → AWS: temporary keyless login (nothing stored).
- Terraform → secrets: read at run time, or generated and stored.
- App → secrets: the app fetches its own at startup.
- **Never:** secrets in Git, config files, container images, or committed settings.

---

## The Rules That Keep It Safe (Governance)

Four layers of protection, so if one fails another still catches the problem:

### 1. Prevent — org-wide rules (SCPs)
Hard limits set at the organization level that **even an account admin can't override**:
- Can't turn off the security/logging tools.
- Can't create old-style AWS users (everyone uses the keyless login).
- Can't leave the organization or use the all-powerful root login.
- Can't create resources outside approved regions (important for data-residency laws).

### 2. Prevent — automated checks in the pipeline
Before any change can merge, automated scans run and **block the merge if something's wrong**:
- Nothing left unencrypted.
- No storage or network left open to the public without an explicit exception.
- Required labels present (owner, team, cost-center, data-classification) — the full set is the
  [tagging standard](architecture.md#tagging-standard).
- Only approved sizes and regions.

### 3. Detect — continuous monitoring
- **Security Hub** checks every account against industry security benchmarks.
- **GuardDuty** watches for threats in every account, reporting to the central security account.
- **AWS Config** keeps a full history of every change to every resource.

### 4. Audit — a complete paper trail
- All activity logs flow to the **central, tamper-proof Log Archive** (can't be edited or deleted).
- **Every change traces back to a pull request, an approved preview, and named approvers** — the Git
  history *is* the official change record.

### Separation of duties (no one person can do it all)
- **The person who writes a change can't approve their own change to Prod** — the system requires a
  *different* person to approve. It's built in, not just a policy.
- **People don't hold Prod change-access** — only the pipeline does, and only after the approval.
- **Look-only and make-changes are separate roles**, so a pull request can't change anything.
- Net effect: **writer ≠ approver ≠ the thing that applies it**, guaranteed by the system.

### Protecting the pipeline itself (it can change Prod, so it's a target)
- Lock every external tool and module to an exact version (by commit ID), never a moving label.
- Require signed commits; automatically watch for known vulnerabilities in dependencies.
- Run secret-scanning and security scans in the pipeline.
