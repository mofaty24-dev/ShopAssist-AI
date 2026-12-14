# ShopAssist - escalation branch

How the human hand-off works in `ShopAssist-AI-Unified-Escalation.json`. Everything runs inside the one workflow; there are no sub-workflows.

## Nodes

| Node | Type | Job |
| --- | --- | --- |
| Escalation Needed? | IF | First gate after the guardrails. True = hand off to a human and skip the bot answer. |
| Escalation Prepare | Code | Builds the ticket (ref, question, last answer, confidence, reason, timestamp) and pauses the thread. |
| Save Escalation Ticket | MongoDB insert | Writes to `escalation_tickets`. |
| Email Escalation Alert | Gmail | Sends the ticket to the support team. Fails soft when no credential is set. |
| Escalation Reply | Code | Customer message: short apology plus the ticket reference. No second explanation of the answer. |
| Fallback Policy | Code | Runs only when the confidence gate fails. Counts misses per thread and decides retry or hand off. |
| Escalate Now? | IF | True = ticket, false = the Safe Fallback message and the normal reply path. |
| Note - Escalation | Sticky note | Where the tuning knobs are. |

## Wiring

- `Prepare & Guardrails` -> `Escalation Needed?` -> true: `Escalation Prepare`; false: `Early Reply?` (the rest of the flow is unchanged).
- `Confident Enough?` false -> `Fallback Policy` -> `Escalate Now?` -> true: `Escalation Prepare`; false: `Safe Fallback` -> `Tag RAG`.
- `Escalation Prepare` -> `Save Escalation Ticket` -> `Email Escalation Alert` -> `Escalation Reply` -> `Output Guard` -> `Audit Log` -> `Respond to Webhook`.

## Triggers

All of them live in `Prepare & Guardrails` and `Fallback Policy`.

1. The customer asks for a human (`customer_requested_human`), instantly.
2. Frustration or urgency in the wording, English or Arabic (`frustration`), instantly, before the bot answers.
3. A second failed answer in the same thread (`repeated_fallback`). The bot gets one recovery attempt first.
4. Low confidence after that one retry. The same counter drives it; `ESCALATE_ON_FIRST_MISS = true` hands off on the first miss instead.
5. A long thread: 8+ turns and any miss (`long_conversation`).

After a ticket, the bot answers that `thread_id` only with "your case is with the team, ticket TKT-..." for 24 hours.

## Before activating

- Attach a Gmail credential to `Email Escalation Alert` and put the real team address in **To** (currently `support@yourstore.com`).
- The MongoDB credential is the shared `MongoDB account`; `escalation_tickets` is created on the first write.
- Optional tuning in `Prepare & Guardrails`: `ESC_CFG.LONG_CHAT_TURNS`, `ESC_CFG.HOLD_HOURS`, `ESC_CFG.ESCALATE_ON_FIRST_MISS`.
- Without Gmail the branch still works: the ticket is saved and the customer still gets the reference.

## Tested

The branch logic was run outside n8n against the real node code: angry message, "I want a human" in Arabic, first miss versus second miss, counter reset after a good answer, long thread, injection still blocked, empty message, and normal routing. All pass.
