# Architecture

## System overview

```mermaid
flowchart TB
    N0["Vapi Voice AI"]
    N1["OpenAI / Gemini"]
    N2["n8n Workflows"]
    N3["CRM / Calendar APIs"]
    N0 --> N1
    N1 --> N2
    N2 --> N3
```

| Layer | Responsibility |
|---|---|
| Vapi Voice AI | Real-time speech-to-text, LLM response generation, and text-to-speech |
| OpenAI / Gemini | Conversation intelligence and dynamic prompt handling |
| n8n Workflows | CRM sync, scheduling, and post-call automation |
| CRM / Calendar APIs | Outbound logging and appointment booking |

## Outbound call flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant Vapi
    participant LLM
    participant Lead
    participant n8n
    participant CRM

    Scheduler->>Vapi: Trigger outbound call
    Vapi->>LLM: Stream conversation context
    LLM-->>Vapi: Generate response
    Vapi-->>Lead: Speak response (TTS)
    Vapi->>n8n: Post-call outcome webhook
    n8n->>CRM: Update record + schedule follow-up
```
