# Setup Guide - WhatsApp GPT-4 RAG Chatbot

Complete step-by-step installation and configuration.

## 1. Prerequisites

- **Docker** and **Docker Compose** installed ([Install Docker](https://docs.docker.com/get-docker/))
- **OpenAI API key** ([Get API key](https://platform.openai.com/api-keys))
- **ngrok** for local webhook exposure ([Download ngrok](https://ngrok.com/download))
- **WhatsApp** installed on your phone (use a test/secondary number recommended)

## 2. Clone and Prepare

```bash
git clone <your-repo-url>
cd agentic-part-2
cp .env.example .env
```

## 3. Configure Environment

Edit `.env` and add:

```env
OPENAI_API_KEY=sk-your-openai-api-key
```

Leave `WAHA_API_KEY`, `LANGFLOW_FLOW_ID`, `LANGFLOW_API_KEY` as placeholders for now—you'll fill these in later steps.

## 4. Initialize WAHA

Run WAHA's init command to generate credentials:

```bash
docker run --rm -v "$(pwd)":/app/env devlikeapro/waha init-waha /app/env
```

This creates/overwrites `.env` with:

- `WAHA_API_KEY`
- `WAHA_DASHBOARD_USERNAME` (default: admin)
- `WAHA_DASHBOARD_PASSWORD`

**Important**: After running init, re-add your `OPENAI_API_KEY` to `.env` if it was overwritten.

## 5. Start Docker Services

```bash
docker compose up -d
```

Wait for all services to be healthy. Access:

- **WAHA Dashboard**: http://localhost:3000/dashboard
- **n8n**: http://localhost:5678
- **Langflow**: http://localhost:7860

## 6. Connect WAHA to WhatsApp

1. Open http://localhost:3000/dashboard
2. Log in with credentials from `.env` (e.g., admin / password from init)
3. Create or select the **default** session
4. Click **Start** and wait for status `SCAN_QR`
5. Click the QR icon and scan with WhatsApp on your phone (WhatsApp > Linked Devices > Link a Device)
6. Wait until status shows **WORKING**

## 7. Create Langflow RAG Flow

1. Open http://localhost:7860
2. Create account / log in
3. Create new flow → Select **Vector Store RAG** template
4. Configure:
   - **OpenAI Embeddings**: Add your `OPENAI_API_KEY`
   - **OpenAI Chat**: Model `gpt-4o-mini`, add API key
   - **Prompt**: Use the system prompt from [LANGFLOW_SETUP.md](LANGFLOW_SETUP.md)
5. Load knowledge: Run Load Data Flow → select `knowledge/sample-knowledge.txt`
6. **Publish** the flow
7. In API Access, copy **Flow ID** and create an **API Key**
8. Add to `.env`:

```env
LANGFLOW_FLOW_ID=your-flow-id-uuid
LANGFLOW_API_KEY=your-langflow-api-key
```

See [LANGFLOW_SETUP.md](LANGFLOW_SETUP.md) for full details.

## 8. Configure n8n

### 8.1 Install WAHA Node

1. Open http://localhost:5678
2. Settings (gear) → **Community nodes**
3. Install: `@devlikeapro/n8n-nodes-waha`
4. Restart n8n if prompted

### 8.2 Add Credentials

- **WAHA API**: Host `http://waha:3000`, API Key from `.env`
- Ensure n8n can use env vars `LANGFLOW_FLOW_ID`, `LANGFLOW_API_KEY`, `WAHA_API_KEY`—or hardcode in workflow for testing

### 8.3 Import Workflow

1. Workflows → Add workflow → **Import from file**
2. Select `n8n/workflows/whatsapp-chatbot.json`
3. Update the **Call Langflow RAG** node with your Flow ID and API key (or use env vars)
4. Update **Send WhatsApp message** node with WAHA API key if needed

### 8.4 Get Webhook URL

The imported workflow uses a **Webhook** node. You need a public URL for WAHA to send events to.

**Using ngrok:**

```bash
ngrok http 5678
```

Copy the HTTPS URL (e.g., `https://abc123.ngrok-free.app`). Your webhook URL will be:

```
https://abc123.ngrok-free.app/webhook/waha-message
```

In n8n, open the Webhook node and note the **Production URL** (it may include a path). Use that exact URL in WAHA.

### 8.5 Configure WAHA Webhook

1. Open WAHA Dashboard → Sessions → **default** session
2. In **Webhooks**, add:
   - **URL**: Your n8n webhook URL (from ngrok + webhook path)
   - **Events**: `["message"]`
3. Save

### 8.6 Activate Workflow

Toggle **Active** (top right) on the workflow.

## 9. Verify

1. Send a message (e.g., "Hi") to your WhatsApp number from another phone
2. You should receive a response from the chatbot
3. Check n8n **Executions** for any errors

## 10. Optional: n8n Environment Variables

To avoid hardcoding in the workflow, set these when running n8n (e.g., in `docker-compose.yml` under n8n `environment`):

```yaml
LANGFLOW_FLOW_ID: ${LANGFLOW_FLOW_ID}
LANGFLOW_API_KEY: ${LANGFLOW_API_KEY}
WAHA_API_KEY: ${WAHA_API_KEY}
```

Then ensure `.env` has these values and the compose file passes them through.
