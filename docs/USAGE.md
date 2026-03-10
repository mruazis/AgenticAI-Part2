# Usage Guide - WhatsApp GPT-4 RAG Chatbot

## Using the Chatbot

1. **Start a conversation**: Send any message (e.g., "Hi", "Hello") to the WhatsApp number connected to WAHA
2. **Ask questions**: Type questions related to the knowledge base (see `knowledge/` folder)
3. **Get answers**: The chatbot uses RAG to search the knowledge base and GPT-4 to generate responses

## Supported Inputs

| Input Type | Supported | Notes |
|------------|-----------|-------|
| Text messages | Yes | Primary input |
| Greetings | Yes | Responds warmly |
| FAQ / Knowledge queries | Yes | Uses RAG to find answers |
| Voice messages | No | Not supported in base setup |
| Images | No | Not supported in base setup |
| Media/attachments | No | Text only |

## Example Conversations

**Greeting:**
- User: "Hi"
- Bot: "Hello! How can I help you today?"

**FAQ from knowledge base:**
- User: "What are your hours?"
- Bot: "The chatbot is available 24/7. You can send a message at any time..."

**Out-of-scope:**
- User: "What's the weather?"
- Bot: "I don't have information about that in my knowledge base. I can help with topics like..."

## Adding New Knowledge

1. Add `.txt`, `.md`, or `.pdf` files to the `knowledge/` folder
2. Open Langflow at http://localhost:7860
3. In your RAG flow, run the **Load Data Flow** with the new file
4. New content is immediately available to the chatbot

See [knowledge/README.md](../knowledge/README.md) for details.

## Managing the Stack

**Start services:**
```bash
docker compose up -d
```

**Stop services:**
```bash
docker compose down
```

**View logs:**
```bash
docker compose logs -f
```

**Restart a single service:**
```bash
docker compose restart langflow
```

## Workflow Management (n8n)

- **Activate/Deactivate**: Toggle the switch in the workflow editor
- **View executions**: Executions tab shows each incoming message and response
- **Debug**: Use the "Test workflow" or inspect execution data for errors
