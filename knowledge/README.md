# Knowledge Base for RAG

This folder contains the knowledge sources used by the chatbot's RAG (Retrieval-Augmented Generation) pipeline.

## Included Files

- **sample-knowledge.txt**: A sample FAQ and documentation. Use this to test the chatbot or as a template for your own content.

## Supported Formats

Langflow's Vector Store RAG template typically supports:

- `.txt` - Plain text
- `.md` - Markdown
- `.pdf` - PDF documents (via Read File / Docling parser)

Add your own files (e.g., product documentation, FAQs, manuals) to this folder.

## Loading Knowledge into Langflow

1. Open Langflow at http://localhost:7860
2. Open your RAG flow
3. In the **Load Data Flow**, run the Read File component
4. Select a file from this folder
5. The flow will chunk, embed, and store the content in the vector database
6. Re-run whenever you add or update knowledge files

See [docs/LANGFLOW_SETUP.md](../docs/LANGFLOW_SETUP.md) for detailed instructions.
