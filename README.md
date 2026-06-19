# Production Escalation Agent

A Claude Code skill that detects when a P3 (low-priority) bug has escalated in production, re-prioritises the Jira ticket automatically, and tells the right people what to do — in under 2 minutes.

---

## The Problem

```
Developer               Production              Reality
──────────              ──────────              ───────
Bug found               Bug shipped             500 users hitting the error
Marked P3 ─────────────►                        Error rate: 12%
"low priority"          ← no alert ←            Someone tweets about it

Without agent: Someone reads the tweet → finds the ticket → escalates manually.
               Time lost: 2–4 hours. Damage already done.

With agent:    Describe the incident → agent finds the ticket, measures impact,
               updates Jira, prints notifications.
               Total time: < 2 minutes.
```

---

## How It Works

Built as a **Claude Code skill** using the **Atlassian MCP** (already connected in Claude Code). No extra API keys, no separate service to run.

| What | How |
|---|---|
| Find & update Jira tickets | Atlassian MCP — OAuth, zero manual setup |
| AI reasoning | Claude Code (built-in) |
| Slack / PagerDuty | Agent prints ready-to-copy messages |
| Production metrics | Agent asks you to paste the numbers |

### Escalation Logic

| Users affected (last 1h) | New priority |
|---|---|
| Security / data loss / PII exposed | P0 — immediately |
| SLA breach or revenue drop | P0 — immediately |
| > 1000 users | P0 |
| 100–999 users | P1 |
| 10–99 users | P2 |
| < 10 users | Keep P3, add comment, re-check in 4h |

---

## Demo

### Triage a production alert

```
/production-escalation-agent triage "checkout button throwing 500 for all logged-out users since 14:02 UTC, ~800 users affected"
```

Agent will:
1. Ask for error rate if not provided
2. Search Jira for matching open P3 tickets via MCP
3. Apply escalation rules → determine new priority
4. Update the ticket priority + add comment with evidence
5. Print the Slack message, DM, and on-call script ready to send

### Force-escalate a known ticket

```
/production-escalation-agent escalate GA-412
```

### View escalation history

```
/production-escalation-agent history
```

### Check escalation thresholds before a release

```
/production-escalation-agent rules
```

---

## Setup

**Prerequisites:** Claude Code with Atlassian MCP connected (Settings → MCP → Atlassian → OAuth login).

That is the only setup step. No `.env` file, no API tokens to generate.

**Run:**

```
/production-escalation-agent <command>
```

---

## Project Structure

```
SKILL.md                        ← agent instructions (the brain)
references/
  escalation-rules.md           ← threshold table + service overrides
templates/
  escalation-report.md          ← report format filled per escalation
```

---

## Tech Stack

- **Claude Code** — runs the skill, provides the LLM
- **Atlassian MCP** — Jira search, update, comment, create via OAuth
- **PydanticAI** (referenced in skill design) — agent framework pattern

---

## Sample Output

```
ESCALATION REPORT — GA-412 (P3 → P0)
──────────────────────────────────────
Original priority : P3 (set by Rahul, 2026-06-15)
New priority      : P0
Escalated at      : 2026-06-19 14:32 UTC

Production evidence:
  • Users affected (last 1h): 1,247
  • Error rate: 18.3% (baseline: 0.1%)
  • Endpoint: POST /api/v1/posts/anonymous
  • First seen: 2026-06-19 13:58 UTC (detection lag: 34 minutes)

Why it was P3: "Only triggers when user has no profile picture — low frequency"
Why it is P0:  Anonymous posting launched today → 60% of users hit this path

Immediate actions:
  1. Disable anonymous posting feature flag (fastest mitigation)
  2. Hotfix: handle null profile_picture in PostSerializer
  3. Rollback: revert commit abc1234

── Post to #incidents ──────────────────────────────────────────────
🚨 [P0] GA-412 escalated — 1,247 users affected | 18.3% error rate
Endpoint: POST /api/v1/posts/anonymous | Action: disable feature flag
────────────────────────────────────────────────────────────────────
```
