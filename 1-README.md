# ShopAssist AI

A bilingual (English and Arabic) customer-service agent for an online electronics store, built as a single n8n workflow. It answers policy questions from the store's own documents, helps customers choose a product from the catalog, records the sale, and hands the conversation to a human when it cannot help.

Graduation project for DEPI (Digital Egypt Pioneers Initiative).

## Live demo

- Chat UI: https://shopassist-chat.vercel.app
- Endpoint: `POST https://mohamedfathyy.app.n8n.cloud/webhook/shopassist-orchestrator`

Request body:

```json
{"message": "What is your return policy?", "thread_id": "demo-1", "chat_history": []}
```

Response: `{reply, agent, flag, thread_id, lead_status}`

## What the workflow does

| Branch | Behaviour |
| --- | --- |
| Guardrails | Blocks prompt injection, system-prompt extraction and empty messages. Detects a request for a human, and frustration or urgency, in English and Arabic. |
| Escalation | Builds a ticket, saves it to `escalation_tickets`, emails the team, replies to the customer with the ticket number, then pauses the bot in that thread for 24 hours. |
| Kill switch | Reads `AUTOMATION_ENABLED` from `system_settings` on every message and answers with a maintenance message while it is off. |
| Language | Detects Arabic input and translates it to English before routing, then translates the answer back to Arabic. |
| Router | Keyword rules first (free and deterministic). The LLM router runs only when the keywords are inconclusive, and low confidence asks the customer one clarifying question. |
| RAG agent | LangChain agent with a MongoDB Atlas vector-search tool over `customer_policies_v2`. It answers only from the passages it retrieves. |
| Confidence gate | A second model call checks whether the answer is grounded in the retrieved passages. A failed answer gets one recovery attempt before a human is called. |
| Sales agent | Reads the product catalog and the customer's saved preferences, recommends up to three products, and writes a record to `sales`. |
| Silence Decoder | On conversations of 10+ messages, analyses the chat and returns a frustration score, the main objection, the next best action and a lead status. |
| Output Guard | Every reply passes through it. It blocks leaked prompts, API keys and connection strings, and tags each turn with an intent and an outcome. |
| Audit | Writes every turn to `conversation_turn_audit`. |
| Weekly report | Mondays 09:00: reads the last seven days of sales, summarises them, and stores the report in `sales_reports`. |
| Cost guard | Hourly: sums today's spend from `ai_cost_log`, warns above $5 and switches the bot off above $20. |

## Repository layout

```
ShopAssist-AI-Unified-Escalation.json   the shipped workflow, import this one
ShopAssist_Mongo_HF.json                previous build (MongoDB, Hugging Face embeddings, Groq)
shopassist-local-test.n8n.json          previous build (local Postgres test run)
voltora_shop_dataset.json               10 products and 6 policy documents
ESCALATION-NOTES.md                     how the human hand-off branch works
README.md
```

## Data model

MongoDB Atlas, database `rag_agent`:

| Collection | Contents |
| --- | --- |
| `products_v2` | Product catalog (sku, name, category, description, price_egp, stock, related_skus) |
| `customer_policies_v2` | Policy chunks with 1536-dimension embeddings, searched by the RAG tool |
| `customer_preferences` | Budget, category and use case remembered per thread |
| `conversation_turn_audit` | One row per answered turn |
| `sales` | One row per recorded sale |
| `sales_reports` | Weekly report output |
| `escalation_tickets` | One row per human hand-off |
| `system_settings` | `AUTOMATION_ENABLED` flag |
| `ai_cost_log` | Model cost per call, summed by the cost guard |

The store data in `voltora_shop_dataset.json` is demo data: Voltora Electronics, a fictional Cairo electronics store, with prices in EGP.

## Models

| Nodes | Model | Reason |
| --- | --- | --- |
| Router, translations, Silence Decoder | gpt-5-nano | Short classification and translation work; the cheapest model is enough |
| RAG agent, Sales agent | gpt-4o-mini | Reasoning over retrieved passages and over the catalog |
| Confidence evaluator | gpt-4o-mini, temperature 0 | A judgement call that should not vary between runs |
| Weekly report | gpt-5-mini | The one place a stronger model earns its cost |
| Embeddings | OpenAI text embeddings, 1536 dimensions | Used to index and search `customer_policies_v2` |

## Setup

1. Import `ShopAssist-AI-Unified-Escalation.json` into n8n (built and tested on n8n Cloud, 2.x).
2. Add the credentials:
   - `MongoDB account`: Atlas connection string, database `rag_agent`. Used by every MongoDB node.
   - OpenAI: on the eight model nodes and on `Embeddings OpenAI`.
   - Gmail: on `Email Escalation Alert`, with the real team address in **To** (currently the placeholder `support@yourstore.com`).
3. Collections are created on first write.
4. Atlas Vector Search index `customer_vector_index_v2` on `customer_policies_v2`: path `embedding`, 1536 dimensions, cosine similarity.
5. The policy documents in `voltora_shop_dataset.json` are the source text. They were chunked, embedded with OpenAI embeddings and stored in `customer_policies_v2`, which is what the RAG tool searches.
6. Activate the workflow. The chat webhook, the Monday report and the hourly cost guard start together.

## Notes

- The workflow contains no hardcoded keys. Every secret lives in n8n credentials.
- If the Gmail credential is missing, `Email Escalation Alert` fails soft: the ticket is still saved and the customer still receives the ticket number.
- The Slack cost alert was removed: it needed a webhook URL that was never set up, so it was a dead branch. The kill switch, which is the part that matters, still runs.
