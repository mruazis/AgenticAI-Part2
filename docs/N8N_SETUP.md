# n8n Workflow Setup

This guide configures the n8n workflow that connects WAHA (WhatsApp) to Langflow (AI/RAG).

## Prerequisites

- n8n running (http://localhost:5678)
- WAHA running and session connected (QR scanned)
- Langflow RAG flow published (Flow ID and API key ready)
- ngrok or similar for local webhook (WAHA must reach n8n webhook URL)

## Step 1: Install WAHA Community Node

1. Open n8n at **http://localhost:5678**
2. Go to **Settings** (gear icon) > **Community nodes**
3. Click **Install**
4. Enter: `@devlikeapro/n8n-nodes-waha`
5. Click **Install** and wait for installation to complete
6. Restart n8n if prompted

## Step 2: Add WAHA Credentials

1. Go to **Credentials** (from menu or Home)
2. Click **Add credential**
3. Search for **WAHA API**
4. Configure:
   - **Host URL**: `http://waha:3000` (Docker) or `http://localhost:3000` (local)
   - **API Key**: From your `.env` (WAHA_API_KEY, or from init-waha output)
5. Click **Save**

## Step 3: Import Workflow

1. Go to **Workflows**
2. Click **Add workflow** > **Import from file** (or paste JSON)
3. Select `n8n/workflows/whatsapp-chatbot.json` from this repo
4. Or create manually following the structure below

## Step 4: Configure Workflow Nodes

### WAHA Trigger (or Webhook)

- **WAHA Trigger**: Select your WAHA credential; choose `message` event
- **Webhook URL**: Copy the Production URL (e.g., `https://xxx.ngrok.io/webhook/...`)
- Configure WAHA session webhook (see Step 5)

### HTTP Request (Langflow)

- **Method**: POST
- **URL**: `http://langflow:7860/api/v1/run/{{ $env.LANGFLOW_FLOW_ID }}`
- **Headers**: 
  - `Content-Type`: `application/json`
  - `x-api-key`: `{{ $env.LANGFLOW_API_KEY }}`
- **Body** (JSON):
```json
{
  "input_value": "{{ $json.payload.body }}",
  "session_id": "{{ $json.payload.from }}",
  "input_type": "chat",
  "output_type": "chat"
}
```

Use n8n expressions or static values from your `.env` if configured in n8n.

### Extract Langflow Response

Use an **Expression** or **Set** node to get:
```
{{ $json.outputs[0].outputs[0].results.message.text }}
```
(Adjust path if your Langflow response structure differs.)

### WAHA Send Text

- **WAHA Action** node: "Send Text"
- **Chat ID**: `{{ $('WAHA Trigger').item.json.payload.from }}`
- **Text**: `{{ $json }}` (the extracted Langflow response)
- **Session**: `default`

If using HTTP Request instead:
- **URL**: `http://waha:3000/api/sendText`
- **Method**: POST
- **Headers**: `X-Api-Key`: your WAHA API key
- **Body**: `{ "chatId": "{{ $('...').item.json.payload.from }}", "text": "{{ $json }}", "session": "default" }`

## Step 5: Configure WAHA Session Webhook

1. Open WAHA Dashboard: **http://localhost:3000/dashboard**
2. Go to **Sessions** > select or create `default` session
3. In **Webhooks**, add:
   - **URL**: Your n8n webhook URL (from WAHA Trigger or Webhook node)
   - **Events**: `["message"]`
4. Save and ensure session is **WORKING** (QR scanned)

## Step 6: ngrok for Local Webhooks

WAHA needs to send webhooks to n8n. If n8n is on your machine, use ngrok:

1. Install ngrok: https://ngrok.com/download
2. Run: `ngrok http 5678`
3. Copy the HTTPS URL (e.g., `https://abc123.ngrok-free.app`)
4. In n8n: **Settings** > **Webhook URL** > set to your ngrok URL (or use per-workflow webhook)
5. WAHA webhook URL: `https://abc123.ngrok-free.app/webhook/your-webhook-path`
6. For WAHA Trigger: the Production URL from the node is the one to use

## Step 7: Activate Workflow

1. Toggle **Active** in the workflow (top right)
2. Send a test message to your WhatsApp number
3. Verify response from the chatbot

## Troubleshooting

- **No response**: Check n8n executions for errors; verify Langflow URL and API key
- **WAHA timeout**: Ensure ngrok is running and URL is correct
- **"fromMe" messages**: Add IF node to skip when `payload.fromMe === true`
- **Langflow 401**: Check x-api-key and that flow is published
