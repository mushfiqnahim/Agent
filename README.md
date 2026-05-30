# Agent - CREA 
# Autonomous WhatsApp AI Assistant (OpenClaw Architecture)

I built a self-hosted, privacy-first AI digital double that manages my WhatsApp chats when I'm away or offline. Running completely locally on Linux using the OpenClaw framework, this agent automatically handles scheduling, checks my availability, and answers personal FAQs using a local knowledge base.

## 🚀 What It Does

- **Auto-Reply When Offline:** Automatically steps in to reply to incoming WhatsApp messages the moment I set my status to away or go offline.
- **Smart Scheduling (RAG):** If someone asks to meet up or check my availability, the agent dynamically parses the message, searches my local routine and upcoming work calendar, and gives an accurate answer.
- **Conflict Resolution:** It doesn't just guess; it checks if I have a pre-existing commitment at that time and will either confirm the meeting or suggest a better time slot.
- **Sounds Like Me:** It uses localized context to reply naturally and concisely, matching my personal communication style.

## 🛠️ The Tech Stack

- **Framework:** OpenClaw Engine
- **Brain (LLM):** OpenAI Codex & Local Ollama Search
- **WhatsApp Bridge:** Open-source `whatsapp-web.js` library
- **OS:** Linux (Optimized to run smoothly on an 8GB RAM laptop)

---

## 📐 How It Works Under the Hood

The architecture is entirely event-driven. Everything stays on my local machine to keep my personal data secure:

```text
[Incoming WhatsApp Message]
             │
             ▼
   [OpenClaw Gateway] ──► (Checks Status) ──► [If Offline]
             │
             ▼
   [Generate Search Query]
             │
             ▼
   [Ollama Search Index] ──► (Finds Routine/Timeline Chunks)
             │
             ▼
   [OpenAI Codex Engine] ──► (Drafts Reply based on my tone) ──► [Sent via WhatsApp Web JS]
