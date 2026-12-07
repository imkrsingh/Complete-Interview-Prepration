# AX05. Real-Time Voice AI Agents (WebSockets, WebRTC, VAD and Live APIs)

**Interview Answer (Simple):**
Traditional voice bots felt robotic because they chained three slow steps (`Audio -> STT Whisper -> LLM -> TTS -> Audio`), taking 3–5 seconds per reply. Modern **Real-Time Voice AI** (like **Gemini Live API** or **OpenAI Realtime API**) streams bidirectional audio directly over **WebSockets or WebRTC** with sub-500ms latency, supporting **VAD (Voice Activity Detection)** and **barge-in**—so the user can interrupt the AI mid-sentence naturally, just like a phone call.

**Key Points:**
- **WebRTC vs WebSockets:** Use **WebRTC** from browser/mobile clients for ultra-low-latency audio/video with echo cancellation; use **WebSockets** for server-to-server telephony (Twilio).
- **VAD (Voice Activity Detection):** Detects when the user starts/stops speaking so the AI pauses immediately on interruption.
- **Ephemeral Tokens:** Never expose your main API key in React—your Node.js backend mints short-lived ephemeral tokens for the browser's WebRTC/WebSocket session.

**Example:**
```text
Browser (Mic/Speaker) <--[WebRTC + Ephemeral Token]--> Realtime Voice LLM
                                                          └── Tool Call -> Node.js Backend DB
```

**Hindi Summary:**
Real-Time Voice AI mein **WebRTC/WebSockets** par seedha audio stream hota hai (3–5s lag ke bajay <500ms). **VAD** se user AI ko beech mein interrupt (barge-in) kar sakta hai, aur browser ke liye backend se Ephemeral Token dete hain.
