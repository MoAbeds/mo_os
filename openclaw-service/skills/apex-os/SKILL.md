---
name: APEX OS
description: Deep integration with the APEX OS enterprise platform, unlocking contacts, CRM, billing, and global Voice Command functionalities.
---

# APEX OS Skill

This skill grants OpenClaw direct access to the APEX OS backend, allowing seamless read/write operations to the user's CRM, Sales Pipeline, Notes, and Tasks.

## Voice Command Patterns (when user speaks via Voice Wake)

OpenClaw features Voice Wake capabilities (e.g., "Hey Molty" or "Hey OpenClaw"). When activated, audio streams through OpenClaw and hits the unified parser. 

To bridge OpenClaw Voice Wake commands seamlessly into APEX OS, use the following payload mappings:

1. **Task Action**
   When user says: "Add task [task name] due [day]"
   - Execute HTTP POST against `/api/voice/parse-command` OR directly to `/api/internal/tasks/create` internally.
   - Example extracted structure:
     `{ "type": "create_task", "title": "[task name]", "due_date": "[parsed date]" }`

2. **Expense Action**
   When user says: "Log expense [amount] [description] for [category]"
   - Extract into: `{ "type": "log_expense", "title": "[description]", "amount": 45, "category": "Meals & Entertainment", "mode": "business" }`
   - POST to `/api/internal/expenses/create`

3. **Note Action**
   When user says: "Quick note: [content]"
   - Extract title from the first sentence or summarizing context.
   - POST to `/api/internal/notes/create`

4. **Information Retrieval (Agenda Analytics)**
   When user says: "What's on my agenda today?"
   - Perform a composite GET against `/api/internal/summary` and `/api/internal/tasks?due=today`
   - Formulate a brief conversational summary to speak back using ElevenLabs TTS via OpenClaw's response mechanism.

5. **Financial Query**
   When user says: "How much have I spent this week?"
   - GET `/api/internal/expenses?date_from=monday&date_to=today`
   - Speak back the total aggregated amount with the leading category breakdown.

## Authentication
Ensure all proxied requests to APEX OS from OpenClaw carry the configured `Bearer` token representing the authenticated user instance. All backend endpoints in APEX OS enforce RLS (Row Level Security) and require standard Supabase JWT validation.
