# Cost Management

Cost is a real design trade-off, especially with **50+ teams and 150+ AWS accounts**. This doc covers:
whether to use AWS's managed setup or build our own, what actually drives the bill (and how it grows),
how our design choices affect cost, and the levers we use to keep spending predictable.

> **All numbers here are rough, ballpark, and depend on your region and usage** — the point is to
> understand *what drives cost and how to control it*, not to quote an exact bill. Always check the AWS
> Pricing Calculator for real figures.

---

## 1. Clearing up a common confusion: Control Tower *is* the landing zone

People sometimes ask "landing zone or Control Tower?" — but that's not a real choice. **Control Tower
is just AWS's ready-made version of a landing zone.** The actual choice is:

| Option | What it is | What it costs |
|---|---|---|
| **Control Tower (managed)** ✅ | AWS's ready-made setup: account creation, guardrails, central logging, sign-on | **No fee for Control Tower itself** — you only pay for the AWS services it switches on |
| **Build it yourself** | Assemble the same thing by hand | Same service costs **plus** a lot of engineering time to build and maintain it |

**The key point:** Control Tower has **no subscription fee**. You pay for the underlying services
either way. So the real difference is **engineering time**:

- **Control Tower** — almost no extra cost beyond the services; you just accept its way of doing
  things. Recommended.
- **Build it yourself** — you pay heavily in engineer time to build *and keep maintaining* the rules,
  logging, and account creation. Only worth it if Control Tower genuinely doesn't fit.

---

## 2. What actually drives the bill (and how it grows)

Roughly in order of impact at scale. The thing to remember: **per-account costs multiply by ~150**, so
a small "$X per account" item is really "$150X across the org."

| Service | How you're charged | Grows with | Why it matters at scale |
|---|---|---|---|
| **AWS Config** ⚠️ | per change recorded + per rule check | number of resources × how often they change × number of accounts | **Usually the #1 governance cost** — recording everything in every account adds up fast |
| **NAT Gateway** ⚠️ | per hour + per GB of traffic | internet traffic, number of NATs | Surprisingly large; they multiply across teams and zones |
| **GuardDuty** | by the volume of logs analyzed | how busy each account is | Grows with activity, across all ~150 accounts |
| **CloudTrail** | basic logging is free; detailed logging costs | volume of detailed events | Basic is cheap; the detailed per-action logging is the cost |
| **Security Hub** | per check + per finding | number of checks × accounts | Grows with account count |
| **Encryption keys (KMS)** | per key per month + per use | number of keys | A separate key per team (in finance) means more keys — a cost we accept for safety |
| **Network Hub (Transit Gateway)** | per connection-hour + per GB | number of teams + cross-traffic | Central cost, but cheaper than wiring every team to every other team |
| **Secrets Manager** | per secret per month + usage | number of secrets | Use the cheaper Parameter Store for things that don't rotate |
| **Storage (state + logs)** | storage + requests | log retention | State is tiny; the **audit log archive is the part that grows** |
| **State lock database** | tiny | — | **Removed entirely** by using built-in locking instead |
| **GitHub Actions** | free tier, then per minute | how much CI runs | "Only check what changed" keeps this down |

**Bottom line:** at this scale, the big costs are **Config, NAT, and log storage** — *not* Control
Tower (free) and *not* the deploy pipeline (cheap).

---

## 3. How our design choices help with cost

Several decisions made elsewhere in this design are partly about cost:

| Decision | Effect on cost |
|---|---|
| **Keyless login instead of our own build servers** | No servers sitting idle, nothing to maintain — near-zero idle cost |
| **No Atlantis / Vault-by-default / extra orchestrators** | Each would mean servers to run and staff; staying serverless avoids that |
| **Built-in state locking** | Removes the lock database entirely — across ~750 setups |
| **Separate state per component** | Faster, smaller checks = fewer CI minutes |
| **Parameter Store for low-sensitivity config** | It's free for standard values; pay for Secrets Manager only when something needs rotation |
| **Central Network Hub** | Combines internet exits and avoids per-GB charges |
| **Only checking what changed** | CI cost doesn't grow as more teams join |

---

## 4. Levers to keep cost down

The most useful knobs, most impactful first:

1. **Limit what AWS Config records** — don't record every resource type in every account. This is the
   single biggest governance-cost lever.
2. **Move old logs to cheaper storage** — keep audit logs for the required years, but in cold/cheap
   storage, not expensive hot storage.
3. **Shut down non-prod overnight + size it smaller** — Dev/Staging don't need to run 24/7 or be as
   big as Prod. This is already built into the per-environment config.
4. **Route traffic through the Network Hub and use private endpoints** — cuts the NAT traffic charges.
5. **Combine security findings centrally** instead of per account.
6. **Require cost labels on everything** (owner, team, cost-center) — already enforced automatically,
   which is what makes per-team cost reporting possible. The full list and how it's enforced is the
   [tagging standard](architecture.md#tagging-standard).
7. **Set budgets and spend alerts** per account/team — warn before overspending.
8. **Don't over-create encryption keys** — one per team is enough; don't make one per resource.

---

## 5. Charging cost back to each team

Because each team has its own accounts and everything is labeled, working out who spent what is easy:

```
AWS cost reports
   └─ group by account (= team + environment)   → spend per team, per environment
   └─ group by cost label (cost-center)         → charge each team for its own usage
   └─ budgets per team                          → alerts before overspending
```

Keeping teams fully separate pays off here too: **a team's spend is simply its own account's bill** —
nothing shared to untangle. The few shared accounts (Network Hub, Log Archive) are platform overhead,
split across teams or just absorbed by the platform.

---

## In short

- **Control Tower is free** — you pay for the services either way, so use it unless it really doesn't
  fit. Building it yourself mainly costs engineering time.
- At 150+ accounts the real costs are **Config, NAT, and log storage** — not the pipeline.
- Our keyless, serverless, built-in-locking choices keep platform and CI cost **roughly flat as teams
  grow**.
- The levers above (limit Config, age out logs, shut down non-prod, use endpoints, label everything,
  set budgets) keep spending predictable and **easy to attribute to each team**.
