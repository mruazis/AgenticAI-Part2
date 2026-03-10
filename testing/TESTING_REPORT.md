# Testing Report - WhatsApp GPT-4 RAG Chatbot

Use this template to document chatbot performance across 5+ user scenarios.

## Test Environment

| Item | Value |
|------|-------|
| Date | _YYYY-MM-DD_ |
| Tester | _Name_ |
| WAHA version | _e.g., latest_ |
| n8n version | _e.g., latest_ |
| Langflow version | _e.g., latest_ |
| OpenAI model | gpt-4o-mini |
| Test WhatsApp number | _+XX..._ |

---

## Scenario 1: Greeting

| Field | Value |
|-------|-------|
| **Input** | Hi |
| **Expected output** | Friendly greeting response (e.g., "Hello! How can I help you today?") |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 2: FAQ from Knowledge Base

| Field | Value |
|-------|-------|
| **Input** | What are your hours? |
| **Expected output** | Answer from knowledge base (e.g., "24/7" or similar) |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 3: Follow-up Question

| Field | Value |
|-------|-------|
| **Input** | (After asking about hours) How do I add my own knowledge? |
| **Expected output** | Context-aware answer about adding knowledge (from knowledge base or prior context) |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 4: Out-of-Scope Question

| Field | Value |
|-------|-------|
| **Input** | What is the capital of France? |
| **Expected output** | Polite response indicating the chatbot doesn't have that info, or general answer if LLM responds |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 5: Very Long Input

| Field | Value |
|-------|-------|
| **Input** | _Paste 500+ character message_ |
| **Expected output** | Either a coherent response or graceful handling (no crash/timeout) |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 6: Empty or Edge Case Message

| Field | Value |
|-------|-------|
| **Input** | _(empty message or single emoji)_ |
| **Expected output** | Graceful handling—no crash, possibly "Please send a message" or similar |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Scenario 7: Error Simulation (Optional)

| Field | Value |
|-------|-------|
| **Setup** | Temporarily stop Langflow or use invalid API key |
| **Input** | Any message |
| **Expected output** | "Sorry, I encountered an error. Please try again." or similar fallback |
| **Actual output** | _Fill after test_ |
| **Pass/Fail** | _Pass / Fail_ |
| **Notes** | _Any observations_ |

---

## Summary

| Metric | Value |
|--------|-------|
| Total scenarios | 7 |
| Passed | _Count_ |
| Failed | _Count_ |
| Pass rate | _%_ |

## Recommendations

_Brief notes on improvements, edge cases to fix, or follow-up tests._
