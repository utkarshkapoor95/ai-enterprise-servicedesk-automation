# ServiceNow setup

## What is connected (21 Dec 2026)

- A free ServiceNow Personal Developer Instance (PDI), release Brazil.
- n8n credential "ServiceNow PDI" (Basic Auth: user admin, the instance's subdomain). The password was typed into n8n by the owner, never shared in chat.
- The workflow reads groups, creates incidents and looks up incidents by number. Six real test incidents exist: INC0010001 to INC0010006.

## Keep it alive

A PDI is free but goes to sleep when idle, and one unused for 10 days can be taken back (ServiceNow docs, updated Nov 2026). Before a demo:
1. Sign in at developer.servicenow.com. That wakes the instance and resets the 10 days.
2. Wait until it shows Online, then run one chat test.

If the instance is asleep, the workflow still saves the ticket in `sd_ticket_log` and tells the employee the ServiceNow step failed.

## How the workflow uses ServiceNow

| Step | Node | ServiceNow table |
|---|---|---|
| Duplicate check | Find Duplicate Incident | incident, query `descriptionLIKE<correlation id>` |
| Find the group | Find Assignment Group | sys_user_group, query `name=<group>` |
| Create | Create ServiceNow Incident | incident: short description, description, impact, urgency, category, assignment group |
| Status | Get Incident by Number | incident, query `number=<INC number>`, display values on |

ServiceNow works out the incident's priority from impact and urgency itself. The workflow sends the same impact and urgency it used for its own P1 to P5, so both agree.

## Group mapping

| Workflow team | PDI group |
|---|---|
| Network | Network |
| Microsoft 365 | Software |
| Desktop Support | Hardware |
| Identity and Access | Help Desk |
| Service Request Queue | Service Desk |
| Security Review | IT Securities |
| General Service Desk | Service Desk |

These groups come with the PDI's demo data. In a real company you would map to the company's own groups.

## Helper workflow

"AI ServiceDesk - ServiceNow Setup Check" (unpublished) lists every group in the instance. Use it to check the connection or to find group names.

## A note on security

The n8n server runs on plain http, so the ServiceNow password travelled unencrypted when it was saved. That is acceptable for a throwaway test instance, but the password should not be used anywhere else. For anything real, put n8n behind https first.
