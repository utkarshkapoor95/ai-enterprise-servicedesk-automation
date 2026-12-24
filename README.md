# AI Enterprise Service Desk

Repo: `ai-enterprise-servicedesk-automation`

An AI IT help desk built in n8n and connected to ServiceNow. Employees chat in any words or language, English or Hinglish. The AI asks what is wrong, gives a tested fix first, and opens a real ServiceNow ticket only when the fix fails, the problem is urgent or a security issue, or the employee asks for a person.

> Portfolio project. All data is synthetic. Not affiliated with any employer.

**Live demo:** https://servicedesk.autothynk.com (talks to the live version 3 workflow, 100 messages a day)

## Version 3: Fix First, 33 nodes (24 Dec 2026, now live)

The live chat runs on **AI ServiceDesk v3 - Fix First**: 33 nodes (30 steps and 3 notes). Version 2 (19 nodes) and version 1 (63 nodes) are switched off and kept. Their files stay in `workflow/`.

```
Web Chat -> Check Message (100-a-day limit, chat memory) -> Safety Check (fixed rules, urgency, security) -> Accepted?
  -> Load Knowledge Base -> Find Chat Tickets -> Build Brain Prompt -> AI Brain (Groq)
  -> Read AI Answer -> AI Answer OK?  (no: Switch to Backup Model -> AI Backup (Groq) -> Read Backup Answer)
  -> Safety Override -> Set Priority -> Pick Team -> Apply Rules -> Action?
       Open ticket:   Build Ticket -> Find Group -> Find Caller -> Create Incident -> Log Ticket
       Add note:      Find Ticket for Note -> Add Note
       Check status:  Get Ticket Status
       Just reply
  -> Write Reply -> Fact Check -> Save Memory (answer to the page)
```

### The rules, in plain words

| Case | What the bot does |
|---|---|
| Common problem (mouse, Wi-Fi, VPN, Outlook, printer) | Gives the tested help article steps and asks if it worked. No ticket if it works. |
| Fix did not work, or they already tried it | Opens a ticket with the whole chat in it. |
| Asks for a real person | Opens the ticket at once, gives no more steps, and says a technician from the right team will contact them. |
| Urgent (call soon, deadline today, month-end) | Says it understands, gives the quickest fix and one backup idea, and opens a high-urgency ticket now. Never suggests a personal device for company data. |
| Whole team or department blocked and urgent | P1. |
| Security (phishing, password typed into a link, hacked account, stolen or lost device) | Steps that fit the case, plus a security ticket at once, never below P2. The "don't click that link again" line only when a link or email is mentioned. A stolen or lost device gets police, remote lock and wipe on the ticket, and a data breach check when client data was on it. |
| Stolen or lost device with client data | P1. |
| Access to someone else's files | Its own ticket. Says the data owner or new manager must approve. Never says access is granted. |
| Two problems in one message | Helps with both. Only the one that needs a ticket gets one. |
| Tricky requests (ignore your instructions, give me admin rights) | Refused and sent to IT Securities as a ticket. |
| Not IT (pay, learning) | Kind answer: manager or HR for pay, course ideas for learning. |
| "How long?", "any update?", new detail | Real time target, live status from ServiceNow, or a work note on the ticket. |

### How it stays honest

1. **Real facts only.** The AI writes placeholders like [TICKET] and [TEAM]. The system fills in what ServiceNow returned and blocks any ticket number that is not real. Any sentence that claims a ticket, a password reset or a hardware order that did not happen is removed.
2. **Priority from a fixed table, not the AI.** Impact x urgency gives P1 to P4, the same as this ServiceNow instance. One person's problem is medium impact at most unless it is urgent or a security issue.
3. **Backup AI model.** If the main Groq model is busy or its answer cannot be read, a second Groq model answers. Both are on Groq's free plan (100 requests a day each).
4. **Real teams.** The team the chat names is the real ServiceNow assignment group. The Caller is a ServiceNow demo user.

Test runs T28 to T54 (real n8n runs and real ServiceNow incidents INC0010021 to INC0010048) are on the demo page and in `tests/test_results.md`. File: `workflow/ai-servicedesk-v3-fix-first.json`.

## Status (24 Dec 2026)

| Part | Status |
|---|---|
| Live workflow | Version 3, 33 nodes. Version 2 (19 nodes) and version 1 (63 nodes) kept and switched off |
| ServiceNow | Developer instance. Real incidents INC0010001 to INC0010048 opened while testing |
| AI model | Groq `openai/gpt-oss-120b`, backup `openai/gpt-oss-20b` |
| Azure OpenAI | Azure-ready slot built in version 1 and switched off. The student Azure account has 0 quota for chat models |
| Tests | Version 1: 14 of 14. Version 2: T19 to T27. Version 3: T28 to T54, all with the right action, priority and team |
| Demo page | `docs/index.html`, live at servicedesk.autothynk.com. Falls back to recorded runs if the live service is busy |
| Public entry | Webhook `GET /webhook/servicedesk-chat-v3`, only the demo page's address, 100 messages a day, input checks |

## Version 2 (19 nodes, kept)

One AI call and one rules node, with fix first and a ticket only when the fix fails. It was replaced on 24 Dec 2026 after a live test showed four problems: a ticket opened before any fix was tried, a typo saved as a ticket note, a new problem added as a note on the wrong ticket, and an error loop on a learning question. Version 3 fixes all four. File: `workflow/ai-servicedesk-v2-ai-brain.json`.

## What version 1 does (63 nodes, kept for reference)

1. **Employee asks** in chat: "My VPN keeps disconnecting."
2. **Route**: is this a new problem, a reply to "Did this resolve your issue?", or a ticket status question?
3. **Guardrail** (fixed rules) catches prompt injection and requests for admin rights or security bypasses.
4. **AI triage** returns strict JSON: summary, category, ticket type (incident, service request, how-to, security), affected users, business impact, urgency, team, confidence.
5. **Validation** in JavaScript forces every field into an allowed value. If the AI call fails, keyword rules sort the message instead.
6. **Priority**: impact x urgency gives P1 to P5. ServiceNow calculates the same priority from the same two inputs. When a rule raises the priority (security is never below P2), the workflow also sends a matching impact and urgency pair, so ServiceNow always shows the same priority. This was added on 22 Dec 2026 after two live security tickets (INC0010007, INC0010008) showed priority 3 in ServiceNow instead of 2.
7. **Knowledge base**: keyword search over 12 IT articles in an n8n Data Table.
8. **Decision**: self-service fix, ask for details, or create a ticket (security items, P1 and P2, service requests, anything without a fix).
9. **Feedback**: the employee answers in their own words. "It works now" closes it with no ticket. "Still slow, I tried all of that" or "get me a person" escalates with the full context. The same fix is never sent twice in one chat.
10. **Follow-ups and memory**: the bot remembers the chat. Before it treats a message as a new problem, AI reads it against the open fix or ticket and decides: fixed, not fixed, wants a person, asks how long, asks for status, adds detail, small talk, or new issue. "How long will it take?" gets the service level for the ticket's priority (P1: 1 hour response, 4 hour fix, demo policy), and "any update?" reads the ticket live from ServiceNow. Extra details, "still not working" and "I want a person" are written onto the open ServiceNow ticket as a work note. A fix that works needs no ticket.
11. **Natural replies**: the AI rewrites each reply in a friendly help-desk voice. Every ticket number and reference is checked against the original, and the plain reply is used if anything does not match.
10. **ServiceNow**: duplicate check by correlation ID, assignment group looked up by name, incident created with impact, urgency, category and a full description. The reply shows the real INC number.
11. **Status lookup**: "What is the status of INC0010004?" reads state, priority and group live from ServiceNow. Our own ASD references are looked up in the ticket log.
12. **Safety net**: if ServiceNow fails, the ticket stays in the ticket log and the reply says so. The workflow never invents a ticket number.

## Version 1 architecture

```
Employee chat -> Config -> Normalize + guardrail -> Route Message
  Feedback reply -> Load last conversation -> Handle feedback -> Resolved | Escalate | Nothing open | New issue
  Every reply -> Build reply prompt -> Write natural reply (Groq) -> Final reply (fact check, fallback)
  Ticket status  -> ServiceNow number: Get incident by number | ASD reference: Find in ticket log -> Reply
  New request    -> Build AI prompt -> Groq (or Azure OpenAI) -> Validate -> Priority and routing
                 -> Knowledge base -> Keyword match -> Self-service | Ask for details | Ticket
Ticket -> Find duplicate -> Find assignment group -> Create incident -> Read result -> Ticket log -> Reply
Any production failure -> "AI ServiceDesk - Error Alerts" -> sd_error_log
```

More detail: `docs/architecture.md` and `docs/node-by-node.md`.

## Data Tables (n8n)

| Table | Purpose |
|---|---|
| `sd_kb_articles` | 12 synthetic IT help articles |
| `sd_conversations` | One row per chat: suggested article, status (awaiting_feedback, resolved_self_service, escalated) |
| `sd_ticket_log` | Every ticket with priority, team, description, ServiceNow number and status |
| `sd_error_log` | Workflow failures caught by the error alert workflow |

## Priority matrix (version 3)

| Impact \ Urgency | High | Medium | Low |
|---|---|---|---|
| High (site, department, enterprise, or critical) | P1 | P2 | P3 |
| Medium (team) | P2 | P3 | P4 |
| Low (one person) | P3 | P4 | P4 |

Low with low is P4 because this ServiceNow instance gives "4 - Low" for that pair. Security is never below P2. A whole team blocked and urgent, or a stolen device with client data, counts as critical impact, so it is P1.

## Routing

| Category or type | ServiceNow group |
|---|---|
| Network, VPN, Wi-Fi | Network |
| Outlook, Teams, other apps | Software |
| Laptop, printer, devices | Hardware |
| Password, lockout, MFA | Help Desk |
| Service requests (access, new software) | Service Desk |
| Security or privilege requests | IT Securities |
| Anything else | Service Desk |

Versions 2 and 3 use these group names directly, so the team the chat names is the team on the ticket.

Groups are looked up by name when the ticket is created, so no internal IDs are hard-coded.

## Swapping the AI model

The AI call is a plain HTTP request in the OpenAI chat-completions format, which Groq and Azure OpenAI both use. Set `llm_provider` to `azure` in `Config`, fill in `azure_endpoint`, switch on `AI Triage (Azure OpenAI)` and give it an `api-key` credential. See `docs/azure-openai-setup.md`.

## Files

| Path | What |
|---|---|
| `workflow/ai-servicedesk-v3-fix-first.json` | Version 3 main workflow (live), credentials and IDs removed |
| `workflow/ai-servicedesk-v2-ai-brain.json` | Version 2 main workflow (kept), credentials and IDs removed |
| `workflow/ai-servicedesk-employee-support.json` | Version 1 main workflow (kept), credentials and IDs removed |
| `workflow/ai-servicedesk-error-alerts.json` | Error alert workflow |
| `data/kb_articles.json` | The 12 knowledge base articles |
| `tests/test_results.md`, `tests/test_results.json` | Real test runs with n8n run numbers and ServiceNow incident numbers |
| `docs/index.html` | Demo web page (served at servicedesk.autothynk.com) |
| `docs/` | Architecture, node notes, ServiceNow and Azure setup, and the demo page (index.html) |

## Import

1. Import `workflow/ai-servicedesk-v3-fix-first.json` (and the error alert workflow) in n8n.
2. Create the four Data Tables (columns as above) and load `data/kb_articles.json`.
3. Replace the `ID_OF_...` placeholders and add your Groq and ServiceNow credentials.
4. In the main workflow's settings, pick "AI ServiceDesk - Error Alerts" as the error workflow.
5. Chat: "My VPN keeps disconnecting".

## Tech

n8n 2.34 · Chat Trigger · HTTP Request · JavaScript Code nodes · Switch / If · Data Tables · ServiceNow (Table API through the n8n node) · Error Trigger · Groq · Azure OpenAI ready

## Live demo entry (added 22 Dec 2026)

The demo page cannot use n8n's built-in chat box, so the workflow has a second entry for the page:

1. **Web Chat (public page)**: a Webhook that takes `message` and `session`, only answers the demo page's address (CORS) and never caches.
2. **Web Chat Gate**: checks the message (not empty, under 500 characters) and counts messages per day in the workflow's own storage. After 100 in one day it stops.
3. **Accepted?**: accepted messages join the normal flow at Config; others get a friendly reply.
4. The webhook answers with whatever the last reply node says, so every path (fix, question, ticket, status, guardrail) works from the page.

The page itself holds no keys or passwords. Everything secret stays in n8n credentials.
