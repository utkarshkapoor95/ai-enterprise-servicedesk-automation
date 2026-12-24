# Node by node

## Version 3 (live): AI ServiceDesk v3 - Fix First

33 nodes: 30 steps and 3 sticky notes. Published, and the demo page talks to it at `/webhook/servicedesk-chat-v3`.

| Node | Type | What it does |
|---|---|---|
| Web Chat | Webhook | Takes `message` and `session` from the demo page. Answers only the page's address and never caches. |
| Check Message | Code (JS) | Checks the message (not empty, under 500 characters), counts 100 messages a day (India date), and loads the last 12 messages of this chat. |
| Safety Check | Code (JS) | Fixed rules the AI cannot change: blocks tricky requests (ignore your instructions, admin rights, someone else's password, turning off security). Spots urgency (call or meeting soon, deadline today, month-end, ASAP, also in Hinglish) and security incidents (phishing, password typed into a link, hacked account, odd mail sent from the account, suspicious sign-in, lost or stolen device). |
| Accepted? | If | Accepted messages go on; others get Reply: Limit. |
| Reply: Limit | Code (JS) | Friendly answer for an empty, too long or over-limit message. |
| Load Knowledge Base | Data Table (get) | Reads the 12 help articles from `sd_kb_articles`. |
| Find Chat Tickets | Data Table (get) | Tickets this chat already opened, from `sd_ticket_log`. |
| Build Brain Prompt | Code (JS) | A short natural prompt with three hard rules (fix first; urgent or security means a ticket now; real facts only), the 4 best-matching help articles, this chat's tickets with their time targets, and the chat so far. Adds a note when the message is urgent or a security incident. |
| AI Brain (Groq) | HTTP Request | `openai/gpt-oss-120b` returns JSON: action (reply, create_ticket, add_note, check_status), the reply, the article used and the ticket fields. Retries once. |
| Read AI Answer | Code (JS) | Reads the JSON even if the AI adds extra text. |
| AI Answer OK? | If | A reply or a valid action goes on; otherwise the backup model answers. |
| Switch to Backup Model | Code (JS) | Same request for the backup model, which has its own free daily limit. |
| AI Backup (Groq) | HTTP Request | `openai/gpt-oss-20b`. |
| Read Backup Answer | Code (JS) | Reads the backup answer. If both fail, a friendly "please send that again" line, never the same one twice. |
| Safety Override | Code (JS) | Rules that win over the AI: tricky requests become a security ticket; urgent problems always get a ticket; security incidents get a security ticket with lines that fit the case; asking for a person opens the ticket with no more steps; an access request to someone else's files says approval is needed; one person's problem is medium impact unless urgent or security; a whole team blocked and urgent, or a stolen device with client data, is critical impact (P1). Removes any sentence that claims a ticket, a password reset or a hardware order that did not happen. |
| Set Priority | Code (JS) | Impact x urgency gives P1 to P4, the same table as this ServiceNow instance. Security is never below P2, and a matching pair is sent to ServiceNow so both show the same priority. |
| Pick Team | Code (JS) | The real ServiceNow assignment group for the category. |
| Apply Rules | Code (JS) | One ticket per problem (a second ticket for the same problem becomes a note), notes only with real content, real time targets for "how long", ticket numbers must be real. |
| Action? | Switch | Open ticket, add note, check status, or just reply. |
| Build Ticket | Code (JS) | ServiceNow fields, with the whole chat and the safety notes (for example remote lock and wipe needed, loaner laptop) in the description. |
| Find Group | ServiceNow (get many) | Looks up the assignment group by name. |
| Find Caller | ServiceNow (get many) | Looks up the demo caller (a ServiceNow sample user). |
| Create Incident | ServiceNow (create) | Creates the incident. ServiceNow issues the number. |
| Log Ticket | Data Table (insert) | Saves the ticket with this chat's session id for follow-ups. |
| Find Ticket for Note | ServiceNow (get many) | Reads the open ticket. |
| Add Note | ServiceNow (update) | Writes the new detail as a work note. |
| Get Ticket Status | ServiceNow (get many) | Reads state, priority and group live. The status reply is built only from these values. |
| Write Reply | Code (JS) | Fills in [TICKET], [TEAM], [PRIORITY] and [STATUS] with real values, adds the ticket line if missing, removes time promises like "shortly". |
| Fact Check | Code (JS) | Blocks any ticket number that ServiceNow did not return. |
| Save Memory | Code (JS) | Saves the turn in chat memory (last 12 messages, 2 days) and sends the answer to the page. |

---

## Version 2 (kept, switched off): AI ServiceDesk v2 - AI Brain

19 nodes including 1 sticky note. Switched off on 24 Dec 2026 and kept.

| Node | Type | What it does |
|---|---|---|
| Web Chat | Webhook | Takes `message` and `session` from the demo page. Answers only the page's address and never caches. |
| Gate | Code (JS) | Checks the message (not empty, under 500 characters), counts 60 messages a day, runs fixed safety rules (prompt injection, admin rights, security bypass, someone else's account) and loads the last 10 messages of this chat from the workflow's own storage. |
| Accepted? | If | Accepted messages go on; others get Reply: Limit. |
| Reply: Limit | Code (JS) | Friendly answer for an empty, too long or over-limit message. |
| Load Knowledge Base | Data Table (get) | Reads the 12 help articles from `sd_kb_articles`. |
| Find Chat Tickets | Data Table (get) | Finds tickets this chat already opened, from `sd_ticket_log`. |
| Build Brain Prompt | Code (JS) | Builds one Groq request: the rules, the articles, this chat's tickets with their time targets, the chat so far and the new message (marked as data). |
| AI Brain (Groq) | HTTP Request | One call to `openai/gpt-oss-120b` that returns JSON: action (reply, create_ticket, add_note, check_status), the reply text, the article used and the ticket fields. Retries up to 3 times. Errors do not stop the workflow. |
| Decide Action | Code (JS) | Fixed rules the AI cannot change: the safety check wins, priority from impact x urgency (security never below P2, with a matching pair sent to ServiceNow), real ServiceNow group, no second ticket for the same problem (becomes a note), a real time target for "how long" questions, and a safe fallback if the AI answer cannot be read. |
| Action? | Switch | Open ticket, Note or status, or Just reply. |
| Find Group | ServiceNow (get many) | Looks up the assignment group by name. |
| Find Caller | ServiceNow (get many) | Looks up the demo caller user (a ServiceNow sample user, no real names). |
| Create Incident | ServiceNow (create) | Creates the incident with short description, description (the chat, what was tried, priority reasons), impact, urgency, category, group and caller. ServiceNow issues the number. |
| Log Ticket | Data Table (insert) | Saves the ticket with this chat's session id so follow-ups know about it. |
| Find Incident | ServiceNow (get many) | Reads the ticket live by its INC number. |
| Is Note? | If | Adds a note, or only reports the status. |
| Add Note | ServiceNow (update) | Writes the new detail onto the ticket as a work note. |
| Final Reply | Code (JS) | Fills in [TICKET], [TEAM], [PRIORITY] and [STATUS] with real values, makes sure every ticket reply names the ticket, removes time promises like "shortly", blocks any INC number that is not real, and saves the turn in chat memory (last 12 messages, 2 days). |

---

## Version 1 (kept, switched off)

Workflow: **AI ServiceDesk - Employee Support** (switched off on 22 Dec 2026, kept for reference). 63 nodes including 5 sticky notes. Companion workflows: **AI ServiceDesk - Error Alerts** and **AI ServiceDesk - ServiceNow Setup Check**.

## Entry

| Node | Type | What it does |
|---|---|---|
| Employee Chat | Chat Trigger | Receives the employee's message and a session id. Replies with the output of the last node that runs. |
| Config | Set | Switches: `llm_provider` (groq or azure), `llm_model`, `groq_endpoint`, `azure_endpoint`, `servicenow_enabled` (now true). |
| Normalize Request | Code (JS) | Cleans the message, makes a correlation id (ASD-date-code), spots answers to a suggested fix, both exact (Yes, No, Need human) and in plain words ("still slow", "it works now", "talk to someone"), spots ticket numbers (INC... or ASD-...), and runs guardrail patterns for prompt injection and privilege requests. Sets `route`. |
| Route Message | Switch | Feedback reply, Ticket status, or New request. |

## Ticket status path

| Node | Type | What it does |
|---|---|---|
| Status Source | Switch | ServiceNow number (INC...) or our own reference (ASD-...). |
| Get Incident by Number | ServiceNow (get many) | Reads the incident live, with readable values (state, priority, group). Errors do not stop the workflow. |
| Find Ticket in Log | Data Table (get) | Finds an ASD reference in `sd_ticket_log`. |
| Reply: Ticket Status | Code (JS) | Replies with state, priority, group and last update, or says it was not found, or that ServiceNow could not be reached. |

## Triage path

| Node | Type | What it does |
|---|---|---|
| Build AI Prompt | Code (JS) | Builds one request body in OpenAI chat-completions format, with the classification rules and the message marked as data. |
| LLM Provider | Switch | Sends the request to Groq or Azure OpenAI depending on `llm_provider`. |
| AI Triage (Groq) | HTTP Request | Calls Groq with the existing Groq header credential. Retries once. Errors do not stop the workflow. |
| AI Triage (Azure OpenAI) | HTTP Request | Same request for Azure (model removed, deployment is in the URL). Switched off: the student Azure account has 0 quota. |
| Validate AI Output | Code (JS) | Parses JSON, forces allowed values, applies keyword fallback if the AI failed, applies the guardrail last. |
| Priority and Routing Policy | Code (JS) | Impact x urgency matrix to P1 to P5, SLA target, team routing map. |
| Load Knowledge Base | Data Table (get) | Reads all 12 articles once per run. |
| Keyword KB Match | Code (JS) | Scores articles by keyword hits and category, picks the best one, decides next action. |
| Decide Next Step | Switch | Self-service fix, ask for details, or create ticket. |

## Self-service and clarify

| Node | Type | What it does |
|---|---|---|
| Self-Service Reply | Code (JS) | Writes the reply with numbered steps and "Did this resolve your issue?". |
| Save Conversation State | Data Table (upsert) | Saves the session as awaiting_feedback with article, priority and team. |
| Reply: Self-Service Fix | Code (JS) | Final chat reply. |
| Reply: Ask for Details | Code (JS) | Sends the clarifying question. |

## Feedback path

| Node | Type | What it does |
|---|---|---|
| Load Last Conversation | Data Table (get) | Finds this session's row. |
| Handle Feedback | Code (JS) | Fixed: resolve. Not fixed or wants a person, in any words: build an escalation record from the saved context. Already escalated: point to the open request instead of repeating the fix. A plain-word message about a different problem: treat as a new issue. |
| Feedback Outcome | Switch | Resolved, Escalate, Nothing open, New issue. |

## Chat memory and follow-ups

| Node | Type | What it does |
|---|---|---|
| Load Session | Data Table (get) | Reads this chat's saved state (open fix, escalation). |
| Find Session Tickets | Data Table (get) | Finds tickets already opened in this chat. |
| Build Intent Prompt | Code (JS) | Writes a short summary of the chat for the AI. Skipped on a chat's first message. |
| Needs Intent? | If | Calls the AI only when the chat already has an open fix or ticket. |
| Classify Intent (Groq) | HTTP Request | AI decides: fixed, not fixed, wants a person, how long, status, more detail, small talk, new issue, unclear. |
| Decide Intent | Code (JS) | Turns that into a route. Falls back to keyword rules if the AI fails. |
| Note Needed? | If | True when the employee adds detail, says it is still broken, or asks for a person, and the chat has a ServiceNow ticket. |
| Find Incident for Note / Add Work Note | ServiceNow | Finds the ticket and writes the employee's words onto it as a work note. |
| Follow-up Reply | Code (JS) | Answers time, small talk, extra detail and unclear messages from stored facts and the demo service levels. Status questions go to the live ServiceNow lookup. |

## Natural replies

| Node | Type | What it does |
|---|---|---|
| Build Reply Prompt | Code (JS) | Takes the plain reply as a draft and asks the AI to rewrite it warmly, keeping every fact. |
| Write Natural Reply (Groq) | HTTP Request | Calls Groq. If it fails, the flow carries on. |
| Final Reply | Code (JS) | Checks every INC number, reference, article id and priority. Uses the plain draft if a ticket number is missing or anything was invented. |
| Mark Resolved / Mark Escalated | Data Table (update) | Updates the conversation status. |
| Reply: Resolved / Reply: Nothing Open | Code (JS) | Final chat replies. |

## Ticket path

| Node | Type | What it does |
|---|---|---|
| Build Ticket Payload | Code (JS) | Maps to ServiceNow incident fields: short description, full description with all triage details, impact, urgency, category, and the ServiceNow group name for the team. |
| ServiceNow Enabled? | If | Reads `servicenow_enabled`. |
| Find Duplicate Incident | ServiceNow (get many) | Looks for an incident whose description has this correlation id. Errors do not stop the workflow. |
| Duplicate Found? | If | Reuse the existing incident or create a new one. |
| Use Existing Incident | Code (JS) | Reply with the existing number. |
| Find Assignment Group | ServiceNow (get many, groups) | Finds the ServiceNow group by name (for example Network, Hardware, IT Securities). |
| Create ServiceNow Incident | ServiceNow (create) | Creates the incident with impact, urgency, category, description and assignment group. Errors do not stop the workflow. |
| Read ServiceNow Result | Code (JS) | Shows a number only if it really looks like INC followed by digits. If ServiceNow failed, says so and keeps the ticket in the log. |
| Log Ticket (ServiceNow) / Log Ticket (Pending) | Data Table (insert) | Saves every ticket in `sd_ticket_log`. |
| Pending ServiceNow Setup | Code (JS) | Honest reply: ticket prepared, no number yet. |
| Reply: ServiceNow Ticket / Reply: Ticket Pending ServiceNow | Code (JS) | Final chat replies. |

## Error alerts (separate workflow)

| Node | Type | What it does |
|---|---|---|
| On Workflow Error | Error Trigger | Starts when the main workflow fails in a published (production) run. |
| Format Alert | Code (JS) | Pulls out workflow name, run id, failed node and error message. |
| Log Error | Data Table (insert) | Saves the alert in `sd_error_log`. Add Teams, Telegram or email after it to notify someone. |

## Known limits

- The chat panel inside the n8n editor cannot send messages on this server, because the server's webhook address is set to `localhost`. Tests were run through n8n's own run endpoint with the same chat message format. Fixing it means changing the server setting `WEBHOOK_URL`, which needs the owner's yes.
- Assignment groups are the developer instance's demo groups, looked up by name. A real company would map to its own groups.
- The error alert workflow only fires for published runs, which is how n8n works. It was checked with a test input (run 859).
- One chat message per run is assumed in a few nodes (they read the first item), which matches how the Chat Trigger works.
