# Hi, I'm Harshith

AI engineer in Bengaluru (from Hyderabad), building voice and chat agents: LangGraph orchestration, real-time STT-LLM-TTS, tool calling, MCP, RAG and evals. Portfolio: https://bytetrooper.github.io/portfolio/

## Projects

Open-source demos below are original, runnable and use synthetic data.

### Voice agents
- [local-hindi-voice-bot](https://github.com/ByteTrooper/local-hindi-voice-bot): a fully local English/Hindi Pipecat voice bot (faster-whisper, Qwen2.5-3B tool calling, Kokoro and Piper TTS) with a scripted eval sweep and a written root-cause of a Hindi-after-tool-call failure.
- [live-hindi-english-stt](https://github.com/ByteTrooper/live-hindi-english-stt): real-time Hindi + English speech-to-text web app (FastAPI, WebSocket, faster-whisper on CPU) with a transcript dashboard.
- [langgraph-voice-agent-demo](https://github.com/ByteTrooper/langgraph-voice-agent-demo): a voice-agent turn loop as a LangGraph graph with guardrails, slot filling and replies in English, Hindi and Telugu.
- [bargein-detector](https://github.com/ByteTrooper/bargein-detector): streaming energy VAD for barge-in and end-of-turn, with a reproducible synthetic benchmark that also shows where it fails.
- [indic-voice-text](https://github.com/ByteTrooper/indic-voice-text): Hindi/English text normalisation for TTS (numbers, rupees, times, phone numbers) and script segmentation.
- [stream-tts-chunker](https://github.com/ByteTrooper/stream-tts-chunker): turns streaming LLM tokens into speakable TTS chunks, with Hindi danda handling, abbreviation-safe sentence splits and an early first chunk for lower time to first audio.
- [asr-confidence-router](https://github.com/ByteTrooper/asr-confidence-router): routes an ASR hypothesis to accept, confirm or reprompt from word-level confidences, with strict words, low-confidence spans and threshold calibration.
- [audio-jitter-buffer](https://github.com/ByteTrooper/audio-jitter-buffer): adaptive jitter buffer for streaming audio packets, reordering late arrivals, concealing lost packets and adapting playout delay to measured jitter (RFC 3550 style).

### Evals and tooling
- [voice-agent-evalkit](https://github.com/ByteTrooper/voice-agent-evalkit): scripted multi-turn evals for tool-calling voice agents with tool-call and reply checks, WER and latency percentiles; runs offline against a mock agent.
- [llm-tool-calling-eval](https://github.com/ByteTrooper/llm-tool-calling-eval): a dependency-free harness that scores whether an LLM calls the right tool with the right arguments on multilingual turns.
- [rag-eval-harness](https://github.com/ByteTrooper/rag-eval-harness): BM25 retriever with recall@k, MRR and a grounding score for checking retrieval changes.
- [langgraph-agent-observability](https://github.com/ByteTrooper/langgraph-agent-observability): per-node latency, token and cost tracing for LangGraph agent graphs.
- [indic-asr-bench](https://github.com/ByteTrooper/indic-asr-bench): WER, CER and real-time factor scoring for Hindi, Telugu and English speech-to-text.
- [llm-fallback-router](https://github.com/ByteTrooper/llm-fallback-router): ordered LLM provider failover with per-provider circuit breakers and a latency budget, tested with fake providers and a fake clock.
- [prompt-regression-snapshots](https://github.com/ByteTrooper/prompt-regression-snapshots): golden-snapshot regression checks for LLM replies, with masks for volatile ids, similarity thresholds, number tolerance and required or forbidden phrases.
- [conversation-memory-window](https://github.com/ByteTrooper/conversation-memory-window): a token-budgeted conversation window for LLM agents with pinned messages, tool-call-safe trimming and an optional summary slot.
- [transcript-pii-redactor](https://github.com/ByteTrooper/transcript-pii-redactor): rule-based PII masking for call transcripts: Indian mobile numbers, Aadhaar (Verhoeff), PAN, IFSC, cards (Luhn), email and digits spoken word by word.
- [streaming-tool-call-parser](https://github.com/ByteTrooper/streaming-tool-call-parser): reads streamed LLM tool-call arguments as they arrive and tells you the moment each argument is complete, so a voice agent can act before the closing brace.
- [latency-budget-tracker](https://github.com/ByteTrooper/latency-budget-tracker): per-stage latency budgets for voice and LLM agent pipelines, with p50/p95 overrun reports and a synthetic-turns demo CLI.
- [idempotent-tool-executor](https://github.com/ByteTrooper/idempotent-tool-executor): at-most-once tool execution per idempotency key, with single-flight de-duplication of concurrent calls, retries with exponential backoff and a TTL result cache.
- [tool-policy-guard](https://github.com/ByteTrooper/tool-policy-guard): declarative allow/deny policy for agent tool calls, with argument validators, per-session rate limits and an audit log, denying any tool the policy does not name.
- [context-deduper](https://github.com/ByteTrooper/context-deduper): removes near-duplicate chunks from retrieved context before prompting, using word-shingle Jaccard and containment scoring, with kept-order output and a words-saved report.

### Services and protocols
- [mcp-notes-server](https://github.com/ByteTrooper/mcp-notes-server): a Model Context Protocol notes server in the standard library only, to show what MCP looks like on the wire.
- [mcp-tools-suite](https://github.com/ByteTrooper/mcp-tools-suite): an MCP server with four tools plus a client example and a full stdio round-trip test.
- [fastapi-agent-service](https://github.com/ByteTrooper/fastapi-agent-service): a FastAPI chat-agent service skeleton with Redis session memory, Docker, Compose, Kubernetes manifests and a load test.

## Stack

Python, FastAPI, LangGraph, MCP, RAG, Redis, PostgreSQL, Docker, Kubernetes, AWS.

## Certifications

- [Bangalore Hackathon: Beyond Tool Calling with MCP](https://github.com/ByteTrooper/ByteTrooper/blob/main/certificates/Certificate_Krishna_Harshith.pdf): certificate of participation, Hackmamba x KNOTiC at Quad AI, Bengaluru, 10 December 2026.
- [Bolo & Build](https://github.com/ByteTrooper/ByteTrooper/blob/main/certificates/Bolo_and_Build_Certificate_Krishna_Harshith.pdf): certificate of participation, RepoRally x Wispr Flow voice-build challenge, 14 December 2026.

## Contact

[LinkedIn](https://www.linkedin.com/in/krishna-harshith-a4a11120a) · [Email](mailto:harshithchowtapalli@gmail.com)
