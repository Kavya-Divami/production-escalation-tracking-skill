# Escalation Rules Reference

The agent reads this file when applying escalation logic. Update thresholds here — no skill code changes needed.

---

## Primary Escalation Table

| Impact signal | New priority | Action |
|--------------|-------------|--------|
| Security breach / PII exposed | **P0** | Page on-call immediately. No threshold check needed. |
| Data loss or corruption | **P0** | Page on-call immediately. No threshold check needed. |
| SLA breach (response time > SLA limit) | **P0** | Page on-call immediately. |
| Revenue drop confirmed (payment / subscription path) | **P0** | Page on-call immediately. |
| > 1000 users affected (last 1 hour) | **P0** | Page on-call. Post to #incidents. |
| 100–999 users affected (last 1 hour) | **P1** | Post to #incidents. DM developer + team lead. |
| 10–99 users affected (last 1 hour) | **P2** | Add comment to ticket. DM developer only. |
| < 10 users affected (last 1 hour) | Keep **P3** | Add comment with production evidence. Re-check after 4 hours. |

---

## Off-Hours Adjustment (22:00 – 06:00 local time)

Traffic is lower off-hours, so fewer users affected means proportionally more serious impact.
Halve all user-count thresholds during these hours:

| Off-hours impact | Priority |
|-----------------|---------|
| > 500 users (last 1h) | P0 |
| 50–499 users (last 1h) | P1 |
| 5–49 users (last 1h) | P2 |
| < 5 users (last 1h) | Keep P3 |

---

## Service-Specific Overrides

Some services are so critical that any production error is P0 or P1 regardless of user count.

| Service / Component | Minimum priority | Reason |
|--------------------|-----------------|--------|
| Auth service (login, token, session) | **P0** | Product is unusable without auth |
| Anonymous posting identity isolation | **P0** | SOW zero-tolerance gate — any leak is P0 |
| Payment / billing endpoint | **P0** | Revenue and compliance impact |
| Data export / GDPR endpoints | **P0** | Legal / compliance risk |
| Feed render (home feed blank) | **P1** | Core product experience |
| Search | **P1** | Discovery is primary value |
| Notifications | **P2** | Important but not blocking |
| Settings / preferences | **P2** | Low-frequency, non-blocking |
| Help centre / static pages | **P3** | No user flow depends on it |

---

## Escalation Lag Targets

How quickly should a P3-turned-production-incident be caught?

| New priority after escalation | Target detection lag |
|------------------------------|---------------------|
| P0 | < 5 minutes from first production signal |
| P1 | < 30 minutes |
| P2 | < 4 hours |

If detection lag exceeds these targets, flag it in the escalation report under "Detection lag exceeded target."

---

## What Counts as "Users Affected"

- Unique user IDs that received a 5xx response on the affected endpoint in the measurement window
- If user IDs are not available: unique IP addresses
- If the endpoint is unauthenticated (public): use request count instead (threshold × 5)

---

## Re-check Schedule for Kept-P3

When a production event does not meet escalation thresholds (< 10 users, no special signal), the agent adds a comment to the ticket and schedules a re-check:

- Re-check after 4 hours: if count has grown to threshold → escalate then
- Re-check after 24 hours: add a final comment summarising total impact
- If still below threshold after 24 hours: no escalation; log in history as "monitored, no action"
