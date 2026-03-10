# Troubleshooting - WhatsApp GPT-4 RAG Chatbot

## Common Issues

### No response when sending WhatsApp message

**Possible causes:**
- n8n webhook not reachable (WAHA cannot connect)
- Workflow not activated
- WAHA session not in WORKING state

**Solutions:**
1. Ensure ngrok is running and the URL in WAHA webhook is correct
2. Check n8n workflow is **Active** (toggle on)
3. Verify WAHA session status in dashboard (must be WORKING)
4. Check n8n **Executions**—if no execution appears, WAHA is not reaching n8n

### "Sorry, I encountered an error. Please try again."

**Possible causes:**
- Langflow API error (wrong Flow ID, API key, or flow not published)
- OpenAI API error (invalid key, rate limit, or quota)
- Langflow container down

**Solutions:**
1. Verify `LANGFLOW_FLOW_ID` and `LANGFLOW_API_KEY` in n8n workflow
2. Test Langflow flow in Playground (http://localhost:7860)
3. Check OpenAI API key and usage at platform.openai.com
4. Inspect n8n execution for the exact error (Call Langflow RAG node)
5. Ensure Langflow container is running: `docker compose ps`

### WAHA webhook timeout

**Cause:** WAHA expects a response within ~30 seconds. If Langflow + processing takes longer, WAHA may timeout.

**Solutions:**
1. Respond to webhook immediately, then process async (advanced workflow change)
2. Use a faster/smaller model (e.g., gpt-4o-mini is already fast)
3. Reduce RAG chunk size or limit retrieved documents in Langflow
4. Ensure Langflow and n8n are on same Docker network (low latency)

### Langflow returns empty or irrelevant answers

**Possible causes:**
- Knowledge not loaded into vector store
- Chunk size or overlap misconfigured
- Query not matching stored embeddings

**Solutions:**
1. Re-run Load Data Flow in Langflow with your knowledge file
2. Check Chroma/vector store has documents (inspect in Langflow if possible)
3. Adjust chunk size in Split Text component (e.g., 500–1000 chars, overlap 100–200)
4. Refine system prompt to instruct the LLM to say "I don't know" when context is insufficient

### WAHA session disconnects (stops WORKING)

**Cause:** WhatsApp may log out linked devices after inactivity or due to security.

**Solutions:**
1. Open WAHA dashboard, stop session, start again, and scan new QR code
2. Ensure the phone with WhatsApp stays connected to internet
3. Avoid logging into multiple WAHA instances with same number
4. Check WAHA docs for session persistence options (e.g., GOWS engine)

### n8n "Cannot find module" or WAHA node missing

**Cause:** Community node not installed or n8n restarted before install completed.

**Solutions:**
1. Settings → Community nodes → Install `@devlikeapro/n8n-nodes-waha`
2. Restart n8n: `docker compose restart n8n`
3. Ensure `N8N_REINSTALL_MISSING_PACKAGES=true` in docker-compose for persistent installs (or use a volume for `~/.n8n/nodes`)

### Docker: "env file .env not found"

**Cause:** `.env` was not created.

**Solutions:**
1. Copy: `cp .env.example .env`
2. Run WAHA init: `docker run --rm -v "$(pwd)":/app/env devlikeapro/waha init-waha /app/env`
3. Fill in `OPENAI_API_KEY` and other keys

### OpenAI rate limit or 429 error

**Cause:** Too many requests or exceeded quota.

**Solutions:**
1. Add delay between messages (rate limiting in n8n)
2. Check OpenAI usage and billing
3. Consider caching for repeated questions (advanced)

## Getting Help

1. Check [WAHA documentation](https://waha.devlike.pro/docs/)
2. Check [n8n documentation](https://docs.n8n.io/)
3. Check [Langflow documentation](https://docs.langflow.org/)
4. Inspect Docker logs: `docker compose logs waha n8n langflow`
