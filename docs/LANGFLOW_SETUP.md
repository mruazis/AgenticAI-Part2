# Langflow RAG Flow Setup

This guide walks through creating the RAG (Retrieval-Augmented Generation) flow in Langflow for the WhatsApp chatbot.

## Prerequisites

- Langflow running (via `docker compose up` - access at http://localhost:7860)
- OpenAI API key (for GPT-4o Mini and embeddings)
- Sample knowledge file in `knowledge/` folder

## Step 1: Create Vector Store RAG Flow

1. Open Langflow at **http://localhost:7860**
2. Click **New Flow**
3. Select the **Vector Store RAG** template (or start from scratch)
4. The template includes two sub-flows:
   - **Load Data Flow**: Ingest files → chunk → embed → store in vector DB
   - **Retriever Flow**: Chat input → embed query → similarity search → prompt → LLM → response

## Step 2: Configure Components

### OpenAI Embeddings

- Locate **OpenAI Embeddings** component(s)
- Add your `OPENAI_API_KEY` (or set in Langflow Settings > Environment Variables)
- Model: `text-embedding-3-small` or `text-embedding-ada-002`

### OpenAI Chat (LLM)

- Locate the **OpenAI** / **OpenAI Chat** component
- Model: `gpt-4o-mini`
- Add your OpenAI API key if not set globally

### Vector Store

- Default: **Chroma DB** (built-in, persists to `LANGFLOW_CONFIG_DIR`)
- Optional: Replace with Astra DB, Qdrant, or other supported stores

### System Prompt

Configure the Prompt component with a system message such as:

```
You are a helpful WhatsApp assistant. Respond warmly to greetings (hi, hello, hey).
For questions, use the provided context from the knowledge base to give accurate answers.
Keep responses concise and WhatsApp-friendly (2-3 short paragraphs max).
If the context doesn't contain relevant information, say so politely and offer to help with something else.
Never make up information—only use what's in the context.
```

## Step 3: Load Knowledge Data

1. In the **Load Data Flow**, click the **Read File** (or similar) component
2. Run the component (or the full Load Data Flow)
3. Select a file from `knowledge/` folder:
   - Use `sample-knowledge.txt` (included) or add your own PDF
   - Supported formats: PDF, TXT, MD, DOCX (depending on components)
4. The flow will chunk the text, generate embeddings, and store in Chroma
5. Run this flow whenever you add new knowledge files

## Step 4: Publish and Get API Details

1. Click **Publish** (or the publish button in the UI)
2. In **API Access** pane, note:
   - **Flow ID**: UUID (e.g., `d2bbd92b-187e-4c84-b2d4-5df365704201`)
   - **API Key**: Create one in Settings > API Keys if needed
3. Test the flow in the Playground
4. Add `LANGFLOW_FLOW_ID` and `LANGFLOW_API_KEY` to your `.env` file

## Step 5: API Endpoint for n8n

n8n will call:

```
POST http://langflow:7860/api/v1/run/{FLOW_ID}
Headers:
  Content-Type: application/json
  x-api-key: {LANGFLOW_API_KEY}
Body:
{
  "input_value": "{{ user message }}",
  "session_id": "{{ payload.from }}",
  "input_type": "chat",
  "output_type": "chat"
}
```

Response extraction path for the message text:
```
outputs[0].outputs[0].results.message.text
```

## Exporting the Flow (Optional)

To save your flow for backup or deployment:

1. In Langflow, use **Export** or **Download** to get a JSON file
2. Save to `langflow/flows/` (e.g., `rag-chatbot-flow.json`)
3. You can re-import this flow on another Langflow instance

## Troubleshooting

- **"No module named openai"**: Ensure OpenAI API key is set
- **Chroma errors**: Check that `LANGFLOW_CONFIG_DIR` volume is writable
- **Empty responses**: Verify knowledge was loaded; re-run Load Data Flow
- **Rate limits**: OpenAI has rate limits; consider adding retry logic in n8n
