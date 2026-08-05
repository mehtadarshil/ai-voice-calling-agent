# AI Voice Calling Agent

Automated outbound voice conversations powered by Vapi and LLM orchestration.

**Role:** AI Automation Engineer · **Timeline:** 2025 · [Architecture](./ARCHITECTURE.md) · [Changelog](./CHANGELOG.md)

## Problem
Sales and support teams spent hours on repetitive outbound calls and manual follow-up logging.

## Solution
A voice AI agent that initiates calls, follows dynamic conversational scripts, answers common questions, and pushes results back to the CRM via automated workflows.

## What it includes
- Voice pipeline (Vapi) — low-latency speech-to-text, LLM response generation, text-to-speech
- Conversation intelligence (OpenAI/Gemini) — dynamic, context-aware prompt handling
- Automation layer (n8n) — CRM sync, scheduling, and post-call actions

See [ARCHITECTURE.md](./ARCHITECTURE.md) for system diagrams and [docs/](./docs) for further detail.

## Results
- Reduced manual calling effort for repetitive outreach
- Automated lead qualification and follow-up scheduling
- Created consistent, measurable conversation outcomes

## Tech stack
**Voice AI:** Vapi  
**LLMs:** OpenAI, Gemini  
**Automation:** n8n  
**Integrations:** CRM APIs, Calendar APIs

## Screenshots
See [screenshots/](./screenshots) — generic layout mockups (no real client branding/data reproduced).

---
*Case study only. Client identity anonymized for confidentiality; no proprietary source code included.* See [LICENSE](./LICENSE).
