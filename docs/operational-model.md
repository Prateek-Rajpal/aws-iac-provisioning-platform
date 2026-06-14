# Operational Model (Running It Everyday)

This doc covers everything *after* the infrastructure first exists: how shared modules are versioned
and updated (Topic 5), how emergencies are handled (Topic 14), how we catch and fix changes made
outside the pipeline (Topic 15), and how a new team gets set up (Topic 12).

---

## 1. Module Lifecycle & Versioning

### Version numbers

Each shared module gets a version number in the form `vMAJOR.MINOR.PATCH`:

| Type | What it means | Example |
|---|---|---|
| **PATCH** `v1.3.0→v1.3.1` | Small bug fix, nothing teams need to do | fix a default, add a missing label |
| **MINOR** `v1.3.1→v1.4.0` | New feature, safe to upgrade | add an *optional* setting with a default |
| **MAJOR** `v1.4.0→v2.0.0` | **A breaking change** | rename/remove a setting, or change something that rebuilds a resource |

### Backwards compatibility & breaking changes

- New settings are **optional with safe defaults** → that's a MINOR; teams don't have to do anything.
- Breaking changes → a **MAJOR**, shipped with upgrade instructions and, where a resource would be
  rebuilt, explicit guidance so **databases are never accidentally deleted**. This is the single most
  important rule.
- A breaking change never sneaks in: teams are pinned to a version and upgrade on purpose.
- **Grace period:** the old major version keeps getting fixes for a set time (e.g. 90 days) so teams
  have time to move over.

### Safety net for databases and other stateful things
Our modules default to "protect from deletion" and "keep a final backup" in Staging/Prod. Any change
that would delete or rebuild a database gets a `danger` label and needs an extra approver (see
[deployment-workflow.md](deployment-workflow.md)).

### How teams pick up new versions

- Each team's config points at a specific version. Releasing a new module version **changes nothing**
  for a team until they choose to move up — they upgrade on their own schedule.
- An automated bot opens a "new version available" pull request; the team's normal review flow shows
  exactly what would change before they accept it.
- Upgrades follow the usual path: try it in Dev → let it run → Staging → Prod.

```
release v1.4.0 (modules repo)
        │  bot opens a PR in live-bu-a
        ▼
   dev/rds version v1.4.0 → preview shows the change → merge → let it run
        ▼
 staging/rds version v1.4.0 → approve
        ▼
   prod/rds version v1.4.0 → 2 approvals → apply
```

### Publishing a module
Format check → validate → lint → security scan → tests → publish the version. A module isn't
published unless all checks pass.

---

## 2. Emergency Changes

**The problem:** production is down, and the normal "open a PR, get it reviewed, then apply" process
is too slow to wait for. The engineer needs to fix AWS *right now*.

**The rule:** yes, they can make a manual fix — but only through a controlled emergency path, and the
fix must be written back into Terraform afterwards so the code and reality stay in sync.

![Emergency change to production — controlled process](../diagrams/emergency-change.drawio.svg)

> 📐 Edit: [emergency-change.drawio](../diagrams/emergency-change.drawio)

### Step 1 — Getting emergency access
- Normally **nobody** can make manual changes to production. For an emergency, the engineer requests
  temporary admin access tied to the incident.
- **A second person must approve it** (you can't grant it to yourself), and it **expires
  automatically** after a short window (e.g. 1 hour).
- It's not a permanent login — it has to be requested fresh for each incident.

### Step 2 — The fix is fully recorded
- The moment that emergency access is used, it **alerts the security team** and **opens a ticket
  automatically**.
- **Every action taken is logged** and stored in a tamper-proof archive, so there's a complete record
  of who did what.

### Step 3 — Putting it back into code (the important part)
A manual fix means the live infrastructure no longer matches the Terraform code. That mismatch must
be fixed within a deadline (e.g. 48 hours):

1. Run the pipeline — it compares code to reality and **shows exactly what was changed by hand**.
2. **Update the Terraform code to match the fix** (or import any new resources that were created).
3. Re-run until the code and live infrastructure **match again** — now the emergency fix lives in
   code like any normal change.
4. A tracker keeps the mismatch **open until it's resolved** — an incident isn't "closed" until the
   code matches reality again.
5. **If the deadline passes** and it's still not done, it **automatically escalates** (reminders to
   the team lead and on-call, then management). This stops emergency fixes from quietly becoming
   permanent, undocumented changes.

The result: people *can* act fast in a real emergency, but nothing they do stays hidden or
permanently out of sync with the code.

---

## 3. Drift Detection & Remediation

"Drift" means the live infrastructure no longer matches the code — usually because someone changed
something by hand (an emergency fix, or a click in the console).

### How we catch it — three signals
- **A scheduled check** (e.g. nightly for Prod) compares code to reality across everything and flags
  any differences. It only reads — it never changes anything.
- **AWS Config** spots resource changes almost as they happen — faster than waiting for the nightly
  check, useful for high-risk resources.
- **Activity-log watching:** any change to Prod that **didn't come from the pipeline** is suspicious
  by definition → alert. This catches manual changes the moment they happen.
- **Only checking what exists** keeps the nightly scan fast even with 150+ setups.

### Reporting
- Differences show up on a **dashboard** (and as alerts to the owning team).
- Each one shows: what changed, which resources, and how long it's been open.
- In regulated industries, **an unexplained difference is treated as a security event** and
  cross-checked against the emergency-access log to confirm there was an approved reason.

### How we fix it

```
difference found
   ├─ Expected (approved emergency fix) → write it into the code → apply → resolved
   ├─ Unexpected / unauthorized         → security alert → investigate → undo it via the pipeline
   └─ Auto-fix (low-risk, opt-in)       → re-apply the known-good setup on a schedule
```

- By default we **alert and let a human re-apply** (auto-undoing things in Prod is risky).
- For simple, low-risk setups, we can turn on **automatic re-applying** of the known-good state.

---

## 4. Account Provisioning & BU Onboarding

### How accounts get created
Through **AWS Control Tower + Account Factory for Terraform (AFT)** — accounts are created from code,
just like everything else, rather than by clicking around the console.

| Piece | What it does |
|---|---|
| **AWS Organizations** | The structure that holds all the accounts and where org-wide rules attach |
| **Control Tower** | Sets up the governed "home" — the rules, central logging, and shared accounts |
| **Account Factory (AFT)** | Creates new accounts from code and auto-installs the standard baseline |

### Why Control Tower + AFT (the trade-off)
- **Control Tower** gives us governance from day one (rules, central logging, audit accounts) without
  building it all ourselves — ideal at 50+ team scale.
- **AFT** lets us create accounts from code and automatically set up the basics (networking, security
  tools, login roles) the moment an account is made.
- **Alternative we considered:** build it ourselves on plain AWS Organizations — full control, but we'd
  have to build and maintain logging, rules, and account creation from scratch. Only worth it if
  Control Tower doesn't fit.
- **One real caveat:** the organization already exists, so in practice this may mean **bringing
  existing accounts into Control Tower** rather than starting fresh — a migration to plan for.

### Onboarding a new team — minutes of human effort

![New BU account onboarding flow](../diagrams/account-onboarding.drawio.svg)

> 📐 Edit: [account-onboarding.drawio](../diagrams/account-onboarding.drawio)

1. The platform team opens a pull request describing the new team (3 accounts, owners).
2. On merge, the **3 accounts are created automatically**, with the standard baseline installed.
3. A **config repo** for the new team is created from a template (ready-made structure + pipeline).
4. The team can start building right away using the shared modules and pipelines.

A new team's *unique* config is a few lines of overrides — the baseline, pipelines, and modules are
all inherited. **The effort is the same whether it's the 2nd team or the 51st** — which is exactly
what "works for 50+ teams" requires.

---

## 5. Who does what, day to day

| Activity | Platform Eng | Team DevOps | Security | App Teams |
|---|---|---|---|---|
| Building & updating shared modules | **R/A** | C | C | I |
| Shared pipelines | **R/A** | C | C | I |
| The landing zone, org rules, account creation | **R/A** | I | C | I |
| A team's own infrastructure changes | C | **R/A** | I | C |
| Reviewing drift (per team) | C | **R/A** | C | I |
| Approving emergency access | I | R | **A** | I |
| Audit / compliance evidence | C | C | **R/A** | I |
| App infrastructure via the catalog | I | C | I | **R/A** |

(R = does the work, A = accountable for it, C = consulted, I = kept informed)
