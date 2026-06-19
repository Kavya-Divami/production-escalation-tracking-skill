# Escalation Report — {{TICKET_ID}} (was {{ORIGINAL_PRIORITY}} → now {{NEW_PRIORITY}})

**Escalated at:** {{TIMESTAMP}} UTC
**Escalated by:** Production Escalation Agent (auto)

---

## Ticket

| Field | Value |
|-------|-------|
| Jira ticket | {{TICKET_ID}} — {{TICKET_TITLE}} |
| Original priority | {{ORIGINAL_PRIORITY}} (set by {{ORIGINAL_REPORTER}} on {{ORIGINAL_DATE}}) |
| New priority | **{{NEW_PRIORITY}}** |
| Rule triggered | {{ESCALATION_RULE}} |

---

## Production Evidence

| Signal | Value |
|--------|-------|
| Users affected (last 1h) | {{USERS_AFFECTED_1H}} |
| Users affected (last 24h) | {{USERS_AFFECTED_24H}} |
| Error rate (current) | {{ERROR_RATE_CURRENT}}% |
| Error rate (baseline) | {{ERROR_RATE_BASELINE}}% |
| Affected endpoint | {{ENDPOINT}} |
| First seen in production | {{FIRST_SEEN}} UTC |
| Monitoring source | {{ALERT_SOURCE}} — {{ALERT_URL}} |

---

## Why It Was {{ORIGINAL_PRIORITY}} Originally

{{ORIGINAL_PRIORITY_REASON}}

*Example: "Happens only when user has no profile picture set. At time of triage ({{ORIGINAL_DATE}}), this path was hit by < 1% of users."*

---

## Why It Is Now {{NEW_PRIORITY}}

{{ESCALATION_REASON}}

*Example: "Anonymous posting feature launched today. 60% of new users have no profile picture — this path is now the default, not the exception."*

---

## Immediate Actions (fastest mitigation first)

1. **{{ACTION_1}}** — {{ACTION_1_DETAIL}}
2. **{{ACTION_2}}** — {{ACTION_2_DETAIL}}
3. **{{ACTION_3}}** — {{ACTION_3_DETAIL}}

*Recommended next step: {{RECOMMENDED_FIRST_ACTION}}*

---

## Notifications Sent

| Channel | Status | Detail |
|---------|--------|--------|
| Jira {{TICKET_ID}} | ✓ Updated | Priority changed + comment added |
| Incident ticket | ✓ Created | {{INCIDENT_TICKET_ID}} linked to {{TICKET_ID}} |
| Slack #incidents | ✓ Posted | {{SLACK_MESSAGE_LINK}} |
| On-call ({{ONCALL_NAME}}) | {{PAGERDUTY_STATUS}} | {{PAGERDUTY_DETAIL}} |
| Developer ({{DEVELOPER_NAME}}) | ✓ DM sent | Notified of escalation |
| Team lead ({{TEAMLEAD_NAME}}) | {{TEAMLEAD_STATUS}} | {{TEAMLEAD_DETAIL}} |

---

## Detection Lag

| Milestone | Timestamp | Lag |
|-----------|-----------|-----|
| P3 originally assigned | {{ORIGINAL_DATE}} | — |
| First production signal | {{FIRST_SEEN}} | {{LAG_ASSIGNMENT_TO_PRODUCTION}} |
| Escalation triggered | {{TIMESTAMP}} | {{LAG_PRODUCTION_TO_ESCALATION}} |
| **Total detection lag** | | **{{TOTAL_DETECTION_LAG}}** |

Target for {{NEW_PRIORITY}}: {{LAG_TARGET}}
Status: {{LAG_STATUS}} *(Within target / Exceeded target)*

---

## For the Retrospective

Questions to answer in the next sprint retrospective:

1. Why was this classified as P3 when {{ESCALATION_TRIGGER_CONDITION}} was a known risk?
2. Could the impact have been predicted at triage time?
3. What would have made this a P1 or P0 at the time of filing?
4. Should we add a service-level override for {{AFFECTED_COMPONENT}} in the escalation rules?
