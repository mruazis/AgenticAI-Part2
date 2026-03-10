# Demo Video Guide - 2–3 Minutes

Script and checklist for recording the WhatsApp GPT-4 RAG Chatbot demo video.

## Equipment

- Screen recorder (e.g., OBS, QuickTime, built-in)
- Phone with WhatsApp (or second device) to send messages
- Running stack: WAHA, n8n, Langflow, ngrok

## Timeline (2–3 minutes)

| Time | Section | Action |
|------|---------|--------|
| 0:00–0:20 | **Intro** | Show project title; briefly state: "WhatsApp chatbot with GPT-4 and RAG using WAHA, n8n, and Langflow." |
| 0:20–0:40 | **Architecture** | Show README or CONVERSATION_FLOW diagram: WhatsApp → WAHA → n8n → Langflow → response. |
| 0:40–0:55 | **Connection** | Show WAHA dashboard with session WORKING; optionally show QR scan step (or say "session already connected"). |
| 0:55–1:20 | **Greeting** | Send "Hi" from phone; show response in WhatsApp. |
| 1:20–1:50 | **FAQ from knowledge** | Ask "What are your hours?" or "What can this chatbot do?"; show RAG-based answer. |
| 1:50–2:10 | **Follow-up** | Ask a follow-up like "How do I add more knowledge?"; show context-aware response. |
| 2:10–2:30 | **Error handling** | Briefly show TROUBLESHOOTING or mention: "If the API fails, the bot sends a fallback error message." (Or briefly stop Langflow, send a message, show fallback, then restart.) |
| 2:30–2:45 | **Closing** | Recap: "RAG for knowledge, GPT-4 for answers, all running locally with Docker. Thanks for watching." |

## Script (Optional Narration)

1. **Intro**: "This is a WhatsApp chatbot powered by GPT-4 and RAG. It uses WAHA for WhatsApp, n8n for workflows, and Langflow for the AI logic."
2. **Architecture**: "Messages go from WhatsApp to WAHA, then to n8n, which calls Langflow for RAG and the LLM, and sends the response back via WAHA."
3. **Demo**: "I'll send a greeting… and a question from the knowledge base… and a follow-up. The bot uses RAG to answer from our documents."
4. **Error handling**: "If the AI service fails, the bot returns a friendly error message instead of crashing."
5. **Closing**: "The whole stack runs in Docker. Setup and troubleshooting are in the repo. Thanks for watching."

## Checklist Before Recording

- [ ] All containers running (`docker compose ps`)
- [ ] WAHA session WORKING (QR scanned)
- [ ] ngrok running and webhook URL set in WAHA
- [ ] n8n workflow active
- [ ] Langflow RAG flow published; knowledge loaded
- [ ] Test messages work (greeting + FAQ)
- [ ] Screen recorder and audio ready
- [ ] Phone/WhatsApp ready to send messages

## Tips

- Use a clear, readable font size for terminal/UI
- Avoid long pauses; trim or speed up if needed
- Keep the demo under 3 minutes
- Mention where to find docs (README, SETUP.md) at the end
