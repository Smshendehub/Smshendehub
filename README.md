# Hi, I'm Saurabh Shende 👋

**AI Developer | Real-Time Voice AI, Conversational Agents & SIP Telephony**  
Bengaluru, India · [LinkedIn](https://www.linkedin.com/in/smshende)

I build production real-time **Voice AI systems** end-to-end—bridging telecom telephony (**SIP, WebRTC, LiveKit, WebSockets**) with low-latency **ASR → LLM → TTS** conversational pipelines in **Python**.

---

### 🔧 Core Stack
- **Voice AI & Speech:** Pipecat, LiveKit, LiveKit SIP, WebRTC, Deepgram ASR, ElevenLabs / Cartesia TTS, Silero VAD, Barge-In & Turn Detection
- **Telephony & Networking:** SIP / SDP / RTP (RFC 3261), SIP Trunking (Inbound/Outbound), FreeSWITCH, `sngrep`, `tcpdump` / Wireshark
- **LLMs, Evals & RAG:** OpenAI / Groq APIs, Function Calling, Prompt Engineering (Hindi, Hinglish & English), RAG (`Chroma`), LLM-as-a-Judge & WER Eval Harnesses, PEFT / QLoRA
- **Backend & Infra:** Python (`asyncio`), FastAPI, PostgreSQL, Redis, Docker, Linux (`systemd`), OpenTelemetry (`OTLP`), AWS S3, GitHub Actions

---

### 📌 Featured Repositories
1. **[livekit-sip-declarative-controller](https://github.com/Smshendehub/livekit-sip-declarative-controller)** — Declarative JSON-driven LiveKit SIP inbound trunk & dispatch-rule reconciler, zombie-trunk detector, and clean outbound `SIP BYE` hangup utilities.
2. **[pipecat-barge-in-and-indic-router](https://github.com/Smshendehub/pipecat-barge-in-and-indic-router)** — Dual-gate PCM16 RMS/dBFS + Silero VAD debounced barge-in processor and real-time Indic/English code-switching language router for voice pipelines.
3. **[voicebot-eval-and-qlora-lab](https://github.com/Smshendehub/voicebot-eval-and-qlora-lab)** — Automated Voicebot evaluation harness (Levenshtein WER, deterministic TTS-safety/tool checks, P50/P95 latency, LLM-as-a-Judge rubric) + 4-bit NF4 QLoRA SFT reference script.
