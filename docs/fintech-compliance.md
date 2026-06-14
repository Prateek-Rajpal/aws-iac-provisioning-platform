# Extra Rules for Regulated Industries (e.g. Finance)

The platform works for any company. But in a **regulated industry like finance**, things like proving
compliance, keeping an unchangeable audit trail, and limiting damage become **hard requirements**, not
nice-to-haves. The design itself doesn't change — these are extra rules layered on top.

---

## The four must-haves

1. **Separation of duties** — the pipeline makes the change; people approve it; no one does both.
2. **An unchangeable record** — logs that can't be edited or deleted, plus every change recorded as a
   pull request.
3. **Automatic rule-checking** — encryption, approved regions, and "nothing public" are enforced by
   the system, not left to memory.
4. **Controlled emergencies** — emergency fixes are allowed, but tracked and put back into code within
   a deadline.

---

## What changes, area by area

### The rules (governance)
- **Data must stay in approved regions** — the system blocks creating anything outside them (e.g.
  EU-only for EU customer data).
- **Every rule maps to an automatic check**, so audits are backed by evidence instead of promises.
- **Industry security benchmarks** are enforced across every account.

### Separation of duties — the big one for finance
- **No one can approve their own change to production** — a different person must review it.
- **Engineers don't hold standing access to change production** — only the pipeline does, and only
  after approval.
- **Look-only and make-changes are separate**, so a pull request can't change anything.

### Logging in
- The keyless login is tied to the exact repo, branch, and environment, so a Dev run can't reach Prod.
- People log in through a single sign-on with **multi-factor authentication required**; **old-style
  AWS users are banned entirely**.
- Every login is tagged so actions can be traced back to a person.

### Secrets
- **We control and audit our own encryption keys**, with **a separate key per team** so one leaked key
  can't affect another team.
- **Short-lived database logins** that are created on demand and expire on their own — so there's
  barely any standing secret to steal.
- **Encryption everywhere**, enforced by the rules (in transit and at rest).
- **Every time a secret is read, it's logged** — who read what, and when.

### Audit trail
- All activity flows to a **central archive that can't be edited or deleted, even by admins**.
- A **full history of every resource change** is kept ("prove this database was always encrypted").
- Every change traces back to a pull request, an approver, and a ticket — **the Git history is the
  official change record auditors need**.

### Keeping teams separate (extra strict)
- Dedicated **security, logging, and audit** accounts (provided by Control Tower).
- **A separate encryption key per team**; teams **can't reach each other over the network by default**
  — any connection is set up on purpose and approved.
- **Private networks by default**; nothing exposed to the internet without an explicit exception, plus
  web-application protection on anything that is; internal traffic stays off the public internet.

### Emergency changes
- Temporary elevated access, **approved by a second person against an incident ticket**, expiring on
  its own.
- Every emergency-access session **alerts security and opens a ticket automatically**.
- **The fix must be put back into code within a deadline (e.g. 48 hours)**; a tracker keeps it open
  until that's done.

### Drift (changes made outside the pipeline)
- **Daily (or more frequent) checks**; **an unexplained change is treated as a security event** and
  cross-checked against the emergency-access log to confirm there was an approved reason.

### Protecting the pipeline itself
- Lock every tool and module to an exact version; **require signed commits**; automatically watch for
  known vulnerabilities; run security and secret scans. The pipeline can change production, so it's
  treated as part of the attack surface.

---

## In short

The platform already does most of what regulators ask for — keyless logins, separated state per part,
guardrailed building blocks, every change via pull request, and built-in governance. Regulated mode
just **turns the optional dials up to mandatory**: unchangeable audit logs, per-team encryption keys,
data-residency limits, enforced separation of duties, short-lived database logins, and a firm deadline
for putting emergency fixes back into code.
