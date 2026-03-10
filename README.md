# WhatsApp GPT-4 RAG Chatbot

A WhatsApp chatbot integrated with OpenAI GPT-4o Mini and Retrieval-Augmented Generation (RAG), built with WAHA, n8n, and Langflow.

## Architecture

```mermaid
flowchart TB
    subgraph User [User Device]
        WA[WhatsApp App]
    end

    subgraph Docker [Docker Compose Stack]
        subgraph WAHA [WAHA Container]
            WAHA_API[HTTP API :3000]
            WAHA_Session[WhatsApp Session]
        end

        subgraph n8n [n8n Container]
            WAHA_Trigger[Webhook/Trigger]
            HTTP_Node[HTTP Request to Langflow]
            Send_Text[Send WhatsApp Message]
        end

        subgraph Langflow [Langflow Container]
            RAG_Flow[Vector Store RAG Flow]
            GPT4[GPT-4o Mini]
            VectorDB[(Chroma DB)]
        end
    end

    WA <-->|QR Link| WAHA_Session
    WA <-->|Messages| WAHA_API
    WAHA_API -->|Webhook message event| WAHA_Trigger
    WAHA_Trigger --> HTTP_Node
    HTTP_Node -->|POST /run| RAG_Flow
    RAG_Flow --> VectorDB
    RAG_Flow --> GPT4
    RAG_Flow -->|Response| HTTP_Node
    HTTP_Node --> Send_Text
    Send_Text -->|sendText API| WAHA_API
    WAHA_API --> WA
```

**Flow**: WhatsApp message → WAHA webhook → n8n → Langflow (RAG + GPT-4) → n8n → WAHA sendText → WhatsApp.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- [OpenAI API key](https://platform.openai.com/api-keys)
- [ngrok](https://ngrok.com) or similar (for local webhook testing)
- WhatsApp on your phone (for QR scan)

## Quick Start

1. **Clone and configure**
   ```bash
   git clone <your-repo-url>
   cd agentic-part-2
   cp .env.example .env
   ```

2. **Initialize WAHA**
   ```bash
   docker run --rm -v "$(pwd)":/app/env devlikeapro/waha init-waha /app/env
   ```
   This creates/updates `.env` with WAHA credentials. Add your `OPENAI_API_KEY` to `.env`.

3. **Start services**
   ```bash
   docker compose up -d
   ```

4. **Setup WAHA WhatsApp**
   - Open http://localhost:3000/dashboard
   - Start the default session and scan the QR code with WhatsApp

5. **Configure Langflow RAG**
   - Open http://localhost:7860
   - Create a Vector Store RAG flow (see [docs/LANGFLOW_SETUP.md](docs/LANGFLOW_SETUP.md))
   - Load knowledge from `knowledge/` folder
   - Publish and add `LANGFLOW_FLOW_ID` and `LANGFLOW_API_KEY` to `.env`

6. **Configure n8n**
   - Open http://localhost:5678
   - Install WAHA node: `@devlikeapro/n8n-nodes-waha`
   - Import workflow from `n8n/workflows/whatsapp-chatbot.json`
   - Configure WAHA session webhook with your n8n webhook URL (use ngrok for local)
   - Add `LANGFLOW_FLOW_ID`, `LANGFLOW_API_KEY`, `WAHA_API_KEY` to n8n environment or workflow
   - Activate the workflow

7. **Test** by sending a message to your WhatsApp number.

## Documentation

| Document | Description |
|----------|-------------|
| [docs/SETUP.md](docs/SETUP.md) | Step-by-step installation and configuration |
| [docs/USAGE.md](docs/USAGE.md) | How to use the chatbot |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common issues and fixes |
| [docs/CONVERSATION_FLOW.md](docs/CONVERSATION_FLOW.md) | Conversation flow diagram |
| [docs/LANGFLOW_SETUP.md](docs/LANGFLOW_SETUP.md) | Langflow RAG flow setup |
| [docs/N8N_SETUP.md](docs/N8N_SETUP.md) | n8n workflow configuration |

## Project Structure

```
.
├── docker-compose.yml    # WAHA, n8n, Langflow
├── .env.example         # Environment template
├── docs/                # Documentation
├── knowledge/           # RAG knowledge source (PDFs, TXT, MD)
├── langflow/flows/      # Exported Langflow flows
├── n8n/workflows/       # Exported n8n workflows
├── testing/             # Testing report template
└── demo/                # Demo video guide
```

## Deliverables

- Working WhatsApp chatbot with GPT-4o Mini + RAG
- Conversation flow diagram ([docs/CONVERSATION_FLOW.md](docs/CONVERSATION_FLOW.md))
- Testing report template ([testing/TESTING_REPORT.md](testing/TESTING_REPORT.md))
- Demo video guide ([demo/DEMO_VIDEO_GUIDE.md](demo/DEMO_VIDEO_GUIDE.md))

## License

MIT - see [LICENSE](LICENSE) for details.
