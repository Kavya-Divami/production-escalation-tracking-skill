---
name: production-escalation-agent
description: Detects when a P3 bug has escalated in production, re-prioritises the Jira ticket, and tells the right people what to do — using your already-connected Atlassian MCP. No API keys needed.
argument-hint: "triage <description> | escalate <ticket-id> | history | rules"
allowed-tools: mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql, mcp__claude_ai_Atlassian__getJiraIssue, mcp__claude_ai_Atlassian__editJiraIssue, mcp__claude_ai_Atlassian__addCommentToJiraIssue, mcp__claude_ai_Atlassian__createJiraIssue, mcp__claude_ai_Atlassian__createIssueLink, mcp__claude_ai_Atlassian__getVisibleJiraProjects, Read
---

# Production Escalation Agent

A developer marks a bug P3. It ships. 500 users hit it in the first hour.
This agent closes that gap — finds the ticket, applies escalation rules, updates Jira, and tells you exactly what to post and who to call.

**No API keys required.** Uses your connected Atlassian MCP for all Jira operations.

---

## How to use

```
escalate GA-412
triage "checkout button throws 500 for logged-out users"
history
rules
```

---

## `triage <description>`

Describe the production problem in plain English, or paste a Sentry/DataDog alert message.

**Step 1 — Understand the incident**

From what the user describes, identify:
- Which endpoint, feature, or component is failing
- The error type (null pointer, timeout, 500, auth failure, etc.)
- When it started

If the user has not provided the production impact numbers, ask exactly this:

> "How many users were affected in the last 1 hour, and what is the current error rate? (You can paste this from Sentry/DataDog or estimate.)"

Wait for the answer before proceeding.

**Step 2 — Find the Jira ticket**

Use `mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql` to search for open P3 tickets.

Try these JQL queries in order until you find a match:
1. `priority = Low AND status != Done AND text ~ "<error keyword>"`
2. `priority = Low AND status != Done AND component = "<component name>"`
3. `priority = Low AND status != Done AND text ~ "<feature name>"`

Match by reasoning — production error messages rarely match ticket titles exactly.
Use the component name, error type, and feature area to find the best candidate.

If no match is found:
- Say clearly: "No matching P3 ticket found."
- Use `mcp__claude_ai_Atlassian__createJiraIssue` to create a new incident ticket at the appropriate priority
- Do not guess at a wrong ticket

**Step 3 — Apply escalation rules**

| Users affected (last 1h) | New priority |
|--------------------------|-------------|
| Security / data loss / PII | P0 — immediately |
| SLA breach or confirmed revenue drop | P0 — immediately |
| > 1000 users | P0 |
| 100–999 users | P1 |
| 10–99 users | P2 |
| < 10 users | Keep P3, add comment with evidence, suggest re-check in 4h |

Off-hours (22:00–06:00): halve all thresholds.

Read `references/escalation-rules.md` for service-specific overrides.

**Step 4 — Update Jira**

1. Use `mcp__claude_ai_Atlassian__editJiraIssue` to update the ticket priority
2. Use `mcp__claude_ai_Atlassian__addCommentToJiraIssue` to add the escalation comment with:
   - Users affected, error rate, endpoint, first seen
   - Which escalation rule triggered
   - Detection lag (time from P3 assigned → now)

**Step 5 — Output notifications for the user to send**

Print ready-to-copy messages — the user sends them, no Slack/PagerDuty API needed.

```
── Post this to #incidents ──────────────────────────────────────────
🚨 [P0] GA-412 escalated from P3

Impact: 1,247 users affected in the last 1h | Error rate: 18.3%
Endpoint: POST /api/v1/posts/anonymous
First seen: 14:02 UTC

Action needed:
• Disable anonymous posting feature flag (fastest)
• Hotfix: handle null profile_picture in PostSerializer
• Rollback option: revert commit abc1234

Jira: [link to ticket]
─────────────────────────────────────────────────────────────────────

── DM this to the ticket reporter ───────────────────────────────────
Hey [name], GA-412 has escalated to P0 in production.
1,247 users are hitting this in the last hour.
Jira is updated. Please join #incidents.
─────────────────────────────────────────────────────────────────────

── Page on-call (P0/P1 only) ────────────────────────────────────────
Call/page: [on-call engineer name from escalation rules]
Say: "P0 incident — GA-412 — [error summary] — join #incidents"
─────────────────────────────────────────────────────────────────────
```

**Step 6 — Print the escalation report**

Fill in `templates/escalation-report.md` and print it in full.

---

## `escalate <ticket-id>`

Force-escalate a specific ticket you already know about.

Example: `escalate GA-412`

1. Fetch the ticket with `mcp__claude_ai_Atlassian__getJiraIssue`
2. Ask: "What is the current production impact? (users affected, error rate)"
3. Apply escalation rules
4. Update Jira priority and add comment
5. Print notifications and escalation report

---

## `history`

Search Jira for tickets escalated in the last 30 days:

JQL: `labels = "auto-escalated" AND updated >= "-30d" ORDER BY updated DESC`

Print a table:

```
P3 Escalations — Last 30 Days
────────────────────────────────────────────────────────────
Ticket   Escalated to  Users affected  Error rate  Lag
────────────────────────────────────────────────────────────
GA-412   P0            1,247           18.3%       34m
GA-389   P1            143             6.1%        2h 12m
────────────────────────────────────────────────────────────
Patterns: [identify which components escalate most, suggest threshold changes]
```

---

## `rules`

Print the contents of `references/escalation-rules.md` in a readable table.

---

## Hard rules

- Never escalate on a single data point. Require at least user count OR error rate OR explicit business impact.
- Never page on-call for P2 or lower.
- Never change a ticket from P0/P1 to P3 — only escalate, never de-prioritise.
- Always explain why the original P3 was reasonable at the time. Goal is learning, not blame.
- Always attach production evidence to the Jira comment.
- If no matching ticket is found, say so clearly and create a new one.
