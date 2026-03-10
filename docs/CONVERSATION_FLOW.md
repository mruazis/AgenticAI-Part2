# Conversation Flow Diagram

This document describes how the chatbot handles different user inputs.

## Flow Overview

```mermaid
flowchart TB
    Start[User sends message] --> Webhook[n8n Webhook receives]
    Webhook --> CheckFromMe{FromMe?}
    CheckFromMe -->|Yes| Skip[Skip - do not respond]
    CheckFromMe -->|No| Langflow[POST to Langflow RAG]
    Langflow --> Success{Success?}
    Success -->|Yes| Extract[Extract response text]
    Success -->|No| Fallback[Use error fallback message]
    Extract --> Send[WAHA Send Text]
    Fallback --> Send
    Send --> Respond[Respond 200 to webhook]
    Skip --> Respond
```

## Input Scenarios

```mermaid
flowchart LR
    subgraph Greeting [Greeting]
        G1["Hi / Hello / Hey"] --> G2[Friendly response from GPT]
    end

    subgraph FAQ [FAQ from knowledge]
        F1["What are your hours?"] --> F2[RAG lookup]
        F2 --> F3[Answer from knowledge base]
    end

    subgraph Unknown [Unknown / Off-topic]
        U1["Random question"] --> U2[RAG finds nothing relevant]
        U2 --> U3[Graceful fallback - polite decline]
    end

    subgraph Error [Error case]
        E1[Langflow/API down] --> E2["Sorry, I encountered an error..."]
    end

    subgraph Media [Media / Voice]
        M1[Voice message / Image] --> M2[Not supported - no text body]
        M2 --> M3[Message may be skipped or ignored]
    end
```

## Scenario Details

| Scenario | User Input Example | Bot Behavior |
|----------|--------------------|--------------|
| **Greeting** | "Hi", "Hello", "Hey there" | Warm, friendly response. GPT handles via system prompt (no specific RAG hit). |
| **FAQ from knowledge** | "What are your hours?", "What can this chatbot do?" | RAG retrieves relevant chunks; GPT generates answer from context. |
| **Follow-up question** | "And how do I add more?" (after FAQ about knowledge) | `session_id` preserves context; GPT can use prior turns. |
| **Out-of-scope** | "What's the capital of France?" | RAG returns weak/no match; GPT says it doesn't have that info and offers to help with other topics. |
| **Error** | Any (when Langflow/OpenAI fails) | Fallback message: "Sorry, I encountered an error. Please try again." |
| **Media / Voice** | Voice message, image | Current flow expects `payload.body` (text). Media has no body; message may be skipped or cause empty input. Future: add Whisper for voice, Vision for images. |
| **Empty message** | Empty string | May result in odd GPT output; consider validation in n8n to skip or respond with "Please send a message." |

## Implementation Notes

- **FromMe filter**: Messages sent by the bot (fromMe=true) are skipped to avoid loops.
- **Session ID**: Uses `payload.from` (WhatsApp user ID) as `session_id` in Langflow for conversation context.
- **Error handling**: HTTP Request node has error output connected to "Error fallback" → same Send WhatsApp path.
