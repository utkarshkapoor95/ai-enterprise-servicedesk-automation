# Architecture, in plain words

## The big idea

Most IT tickets are the same 20 problems again and again: VPN, passwords, Outlook, slow laptops. If the desk can fix those with clear steps, people get help in seconds and engineers only see the hard cases. Cargill calls a version of this "Zero Service Desk". This project shows that idea end to end.

## The paths a message can take (version 3)

- **Fix first**: a common problem gets the tested help article steps and "did it work?". No ticket if it works.
- **Ask one question**: the message is too vague ("help me").
- **Ticket now**: the fix did not work, they ask for a person, it is urgent, it is a security issue, or it is a request (access, new software).
- **Follow-up**: "how long?", "any update?" or a new detail on an open ticket.

The rest of this page describes version 1, which used more fixed paths.

## The paths a message can take (version 1)

0. **Ticket status**: "What is the status of INC0010004?" is answered straight from ServiceNow, no AI needed.

1. **Self-service**: the problem is common, not urgent, and the knowledge base has a fix. The employee gets the steps and is asked "Did this resolve your issue?".
2. **Ask for details**: the message is too vague ("help"). The desk asks one follow-up question instead of guessing.
3. **Ticket**: security items, high priority (P1, P2), service requests that need approval, anything without a fix, and anything the employee says was not fixed.

## Why each design choice

| Choice | Why |
|---|---|
| AI returns strict JSON, then JavaScript checks it | AI can make mistakes. Code makes sure every field is a known value before anything acts on it. |
| Keyword rules as a fallback | If the AI service is down, the desk still sorts messages. This was seen for real during testing. |
| Guardrail runs as fixed rules, not AI | You do not let a chatbot decide whether to grant admin rights. Rules force those to Security Review. |
| Priority from a matrix, not from AI | Priority must be explainable and auditable. AI only gives the inputs (who is affected, how urgent), and fixed rules correct them (one person is medium impact at most unless urgent or security; a whole team blocked and urgent is P1). |
| Safety rules after the AI, too | In version 3 a Safety Override node checks the AI answer: security cases always get a ticket, a person request gets no more steps, and claims of things that did not happen are removed. |
| Backup AI model | If the main model is busy or its answer cannot be read, a second free model answers, so the employee is not left with an error. |
| Knowledge base in a table | Anyone can edit articles without touching the workflow. |
| Keyword search, not vector search | 12 articles do not need embeddings. Keyword match is easy to explain and debug. With hundreds of articles, vector search (RAG) would be the next step. |
| Correlation ID on every request | Ties chat, log and ServiceNow ticket together and stops duplicate tickets. |
| Config node with switches | Change the AI provider or turn ServiceNow on without editing logic. |
| Only real ServiceNow numbers are shown | A number is shown only if ServiceNow returned one. If ServiceNow is down, the ticket stays in the log and the reply says so. |
| Groups looked up by name | No internal ServiceNow IDs are hard-coded, so the same workflow works on another instance. |
| Separate error workflow | Production failures are logged in one place instead of being lost. |

## Data flow for one message

```
"My VPN keeps disconnecting"
  -> session id + correlation id ASD-20261221-XXXXXX
  -> AI: category network, incident, single user, urgency high
  -> matrix: impact Low (3) x urgency High (1) = P3
  -> KB: "vpn" matches KB0001
  -> reply with 5 steps + "Did this resolve your issue?"
  -> conversation saved as awaiting_feedback
"No"
  -> load conversation -> escalate -> ticket for Network team, P3
  -> ServiceNow incident with the Network group, real INC number back to the employee
"What is the status of INC0010007?"
  -> read live from ServiceNow: state, priority, group
```

## Words you may be asked about

- **ITSM**: IT Service Management. The process side of IT support: incidents, requests, priorities, SLAs.
- **Incident**: something is broken. **Service request**: someone wants something new (access, software).
- **SLA**: the promised time to respond and fix, by priority.
- **Impact**: how many people or how much business is hit. **Urgency**: how fast it must be fixed.
- **PDI**: ServiceNow Personal Developer Instance, a free practice ServiceNow.
- **Webhook**: a web address that starts the workflow when something is sent to it.
- **Data Table**: a simple table stored inside n8n.
