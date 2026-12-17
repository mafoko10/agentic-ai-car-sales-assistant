# Agentic AI Car Sales Assistant

An **n8n + Supabase + OpenAI** prototype for a South African dealership. The AI agent can use a Supabase REST tool to look up available vehicles, and has a separate RAG tool for dealership policy documents.

## Architecture

- **Document ingestion:** Manual Trigger → Google Drive Download → Supabase Vector Store (OpenAI embeddings, data loader, text splitter).
- **Customer chat:** Chat Trigger → AI Agent (OpenAI Chat Model + Simple Memory) → Supabase inventory HTTP Request tool and Supabase RAG retrieval tool.

## Current state

- Vehicle inventory tool has been demonstrated in n8n with sample data.
- RAG retrieval is configured to call `match_documents`, but end-to-end success is **not yet verified**.
- Lead capture, finance approvals, WhatsApp integration, and test-drive booking are **not implemented** in this export.
- This is a portfolio prototype, **not a production dealership system**.

## Import into n8n

1. Import `workflows/car-sales-workflow.template.json` in n8n.
2. Reconnect the Google Drive, Supabase and OpenAI credentials through n8n's credential manager.
3. Replace `REPLACE_WITH_YOUR_GOOGLE_DRIVE_DOCUMENT_URL` with your permitted document URL.
4. Replace `YOUR_PROJECT_REF` in the inventory tool URL with your Supabase project reference.
5. Ensure Supabase has the `car_inventory` table and `car_sales_knowledge_base` vector table with appropriate least-privilege access controls and RLS policies.
6. Ensure your vector-search function `match_documents` matches your actual table schema and embedding dimensions.
7. Test ingestion and retrieval separately before running the chat workflow.

## Inventory search

The exported HTTP Request tool uses `GET /rest/v1/car_inventory` with filters selected by the AI (`make`, `model`, `body_type`, `transmission`, and `max_price`). It filters to available vehicles and limits responses to ten rows. This is **not** the `/rpc/search_car_inventory` function.

## Security

- No live credentials or customer records are included in the template.
- Do not commit n8n credential exports, API keys, OAuth tokens, private Drive links, or production customer information.
- Apply Supabase Row Level Security and least-privilege access. A public inventory endpoint should never expose customer or internal dealership data.
- Treat vehicle prices as sample data until connected to a verified live inventory feed.
- Never promise financing approval or confirmed bookings without authorised systems.

## Roadmap

- [ ] Verify RAG `match_documents` retrieval
- [ ] Add privacy-conscious sales lead capture
- [ ] Add test-drive request workflow with human confirmation
- [ ] Add WhatsApp Business integration
- [ ] Add per-dealership tenant isolation and audit logging
