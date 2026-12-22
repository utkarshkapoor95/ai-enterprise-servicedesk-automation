# AI Enterprise Service Desk

Repo: `ai-enterprise-servicedesk-automation`

An AI-powered IT service desk built in n8n and connected to ServiceNow. Employees describe a problem in chat. AI sorts it, a knowledge base offers a fix, and only unresolved or high-impact issues become a real ServiceNow incident, routed to the right group with the right priority. Employees can also ask for the status of any ticket.

> Portfolio project. All data is synthetic. Not affiliated with any employer.

**Live demo:** https://servicedesk.autothynk.com (talks to the published v2 workflow, 60 messages a day)

## Version 2: one AI brain, 19 nodes (22 Dec 2026, now live)

The live chat now runs on **AI ServiceDesk v2 - AI Brain**, a slimmer rebuild of the main workflow: 19 nodes instead of 63. Version 1 is kept, switched off, and its file stays in `workflow/` for reference.

```
Web Chat -> Gate (60-a-day limit, safety rules, chat memory) -> Accepted?
  -> Load Knowledge Base -> Find Chat Tickets -> Build Brain Prompt -> AI Brain (Groq, one call)
  -> Decide Action (fixed priority rule, real ServiceNow team, no repeat tickets) -> Action?
       Open ticket:     Find Group -> Find Caller -> Create Incident -> Log Ticket -> Final Reply
       Note or status:  Find Incident -> Is Note? -> Add Note -> Final Reply
       Just reply:      Final Reply
Final Reply fills in the real ticket number, team and priority, checks no number was made up, saves memory.
```

What changed and why:

1. **Fix first, ticket second.** For a one-person problem the AI gives the help-article fix in its own friendly words, with each step on its own line, and asks if it worked. If it works, no ticket. If the employee says it did not work or they already tried it, a ticket opens with the full chat in the description. Outages, security issues and requests open a ticket straight away.
2. **The AI decides, fixed rules check.** One AI call reads the chat, the 12 articles and this chat's tickets and returns JSON (reply, fix, ticket, note or status). Code then sets the priority from impact x urgency (security never below P2), picks the real ServiceNow group, and turns a second ticket for the same problem into a note.
3. **No made-up facts.** The AI writes placeholders like [TICKET] and [TEAM]. The system fills in the values ServiceNow returned and blocks any INC number that is not real. If the AI answer is broken, the call is retried, and a safe fallback answers from the facts.
4. **Follow-ups.** "How long will it take?" gets the real time target for that ticket's priority (said as a target, not a promise). "Any update?" reads the live ticket. New details are written onto the ticket as a work note.
5. **Matches ServiceNow.** The team the chat names is the real assignment group. The Caller field is filled with a ServiceNow demo user (no real names). ServiceNow's own priority matched the workflow's on every v2 ticket.

v2 test runs (real n8n runs and real ServiceNow incidents) are T19 to T27 on the demo page and in `tests/test_results.md`. File: `workflow/ai-servicedesk-v2-ai-brain.json`.

## Status (22 Dec 2026)

| Part | Status |
|---|---|
| Live workflow | Version 2, 19 nodes, one AI brain (version 1, 63 nodes, kept and switched off) |
| Chat, AI sorting, checks, priority, routing, knowledge base, "Did this resolve your issue?" | Working |
| ServiceNow incident creation, duplicate check, assignment group | Working on a ServiceNow developer instance. Real incidents INC0010001 to INC0010017 opened while testing |
| Ticket status lookup ("status of INC0010004") | Working, reads live data from ServiceNow |
| Error alert workflow | Published, logs failures of the live workflow to a table |
| AI model | Groq, `openai/gpt-oss-120b` |
| Azure OpenAI | Azure-ready slot built and switched off. The student Azure account has 0 quota for chat models |
| Tests | Version 1: 14 of 14 passed with real ServiceNow. Version 2: 9 runs (T19 to T27), all with the right action, priority and team (see `tests/test_results.md`) |
| Demo web page | `docs/index.html`, live at servicedesk.autothynk.com. Chat calls the published workflow over HTTPS and falls back to recorded runs |
| Public entry | Webhook `GET /webhook/servicedesk-chat-v2`, origin check, 60 messages a day, input checks |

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

## Priority matrix

| Impact \ Urgency | High | Medium | Low |
|---|---|---|---|
| High (site, department, enterprise) | P1 | P2 | P3 |
| Medium (team) | P2 | P3 | P4 |
| Low (one person) | P3 | P4 | P5 |

Security items are never lower than P2. P1 and P2 skip self-service.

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

Version 2 uses these group names directly, so the team the chat names is the team on the ticket.

Groups are looked up by name when the ticket is created, so no internal IDs are hard-coded.

## Swapping the AI model

The AI call is a plain HTTP request in the OpenAI chat-completions format, which Groq and Azure OpenAI both use. Set `llm_provider` to `azure` in `Config`, fill in `azure_endpoint`, switch on `AI Triage (Azure OpenAI)` and give it an `api-key` credential. See `docs/azure-openai-setup.md`.

## Files

| Path | What |
|---|---|
| `workflow/ai-servicedesk-v2-ai-brain.json` | Version 2 main workflow (live), credentials and IDs removed |
| `workflow/ai-servicedesk-employee-support.json` | Version 1 main workflow (kept), credentials and IDs removed |
| `workflow/ai-servicedesk-error-alerts.json` | Error alert workflow |
| `data/kb_articles.json` | The 12 knowledge base articles |
| `tests/test_results.md`, `tests/test_results.json` | Real test runs with n8n run numbers and ServiceNow incident numbers |
| `docs/index.html` | Demo web page (served at servicedesk.autothynk.com) |
| `docs/` | Architecture, node notes, ServiceNow and Azure setup, and the demo page (index.html) |

## Import

1. Import both workflow files in n8n.
2. Create the four Data Tables (columns as above) and load `data/kb_articles.json`.
3. Replace the `ID_OF_...` placeholders and add your Groq and ServiceNow credentials.
4. In the main workflow's settings, pick "AI ServiceDesk - Error Alerts" as the error workflow.
5. Chat: "My VPN keeps disconnecting".

## Tech

n8n 2.34 · Chat Trigger · HTTP Request · JavaScript Code nodes · Switch / If · Data Tables · ServiceNow (Table API through the n8n node) · Error Trigger · Groq · Azure OpenAI ready

## Live demo entry (added 22 Dec 2026)

The demo page cannot use n8n's built-in chat box, so the workflow has a second entry for the page:

1. **Web Chat (public page)**: a Webhook that takes `message` and `session`, only answers the demo page's address (CORS) and never caches.
2. **Web Chat Gate**: checks the message (not empty, under 500 characters) and counts messages per day in the workflow's own storage. After 60 in one day it stops, like the Lab0 "Try it" limit.
3. **Accepted?**: accepted messages join the normal flow at Config; others get a friendly reply.
4. The webhook answers with whatever the last reply node says, so every path (fix, question, ticket, status, guardrail) works from the page.

The page itself holds no keys or passwords. Everything secret stays in n8n credentials.
