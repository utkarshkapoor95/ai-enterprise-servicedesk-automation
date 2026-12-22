# Node by node

Workflow: **AI ServiceDesk - Employee Support** (published). 63 nodes including 5 sticky notes. Companion workflows: **AI ServiceDesk - Error Alerts** and **AI ServiceDesk - ServiceNow Setup Check**.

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
