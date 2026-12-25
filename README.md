# ServiceNow NOC Automation

ITIL-aligned incident management for a simulated Network Operations Centre, built on a ServiceNow Personal Developer Instance (March 2026).

The aim was to take out-of-the-box incident logging and add the three things a real NOC depends on: **accountability** (SLAs), **data quality** (mandatory resolution details) and **fast communication** (automatic alerts for critical incidents).

## What I built

| Area | Implementation | Why it matters in a NOC |
|---|---|---|
| SLA governance | Custom SLA definition **"NOC P1 Resolution - 2 Hours"** that starts when a P1 (Critical) incident is created | Every critical outage has a visible resolution deadline |
| Data quality | **UI Policy** that makes *Resolution code* and *Resolution notes* mandatory before an incident can be set to Resolved | Closed tickets always say what was wrong and how it was fixed, which feeds problem management and shift handover |
| Notifications | **Email notification** to the Network Support team as soon as a Critical incident is created | Engineers hear about a P1 immediately instead of finding it in a queue |

## Evidence

### 1. P1 SLA timer running

Test incident INC0010005 ("NOC Simulation: Backbone Fiber Cut - Site Offline") with the custom 2-hour NOC SLA attached and counting down, alongside the default Priority 1 SLA.

![P1 SLA countdown](screenshots/sla-p1-countdown.png)

### 2. Resolve blocked without resolution details

Trying to set the same incident to Resolved with empty resolution fields is blocked by the UI Policy.

![UI Policy blocking resolve](screenshots/ui-policy-resolve-blocked.png)

## Skills demonstrated

ServiceNow ITSM · Incident Management · SLA definitions · UI Policies · Notifications · ITIL v4 incident lifecycle · P1–P4 prioritisation (impact × urgency)

## Try it yourself

1. Request a free Personal Developer Instance at [developer.servicenow.com](https://developer.servicenow.com).
2. **SLA:** Service Level Management → SLA Definitions → New. Table *Incident*, duration 2 hours, start condition *Priority is 1 - Critical*.
3. **UI Policy:** System UI → UI Policies → New on *Incident*. Condition *State is Resolved*; UI Policy Actions make *Resolution code* and *Resolution notes* mandatory.
4. **Notification:** System Notification → Email → Notifications → New on *Incident*. Send when a record is inserted with *Priority is 1 - Critical*, recipient the Network Support group.
5. Create a P1 test incident and check the Task SLAs tab and the resolve behaviour.
