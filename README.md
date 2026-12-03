# Hi, I'm Harshith

AI engineer in Bengaluru, building production voice and chat agents: LangGraph orchestration, real-time STT-LLM-TTS, tool calling, RAG, evals and AWS/Kubernetes deployments.

## Projects

- [local-hindi-voice-bot](https://github.com/ByteTrooper/local-hindi-voice-bot): a fully local English/Hindi Pipecat voice bot (faster-whisper, Qwen2.5-3B tool calling, Kokoro and Piper TTS) with a scripted eval sweep and a written root-cause of a Hindi-after-tool-call failure.
- [voice-agent-evalkit](https://github.com/ByteTrooper/voice-agent-evalkit): scripted multi-turn evals for tool-calling voice agents with tool-call and reply checks, WER and latency percentiles; runs offline against a mock agent.
- [indic-voice-text](https://github.com/ByteTrooper/indic-voice-text): Hindi/English text normalisation for TTS (numbers, rupees, times, phone numbers) and script segmentation.
- [bargein-detector](https://github.com/ByteTrooper/bargein-detector): streaming energy VAD for barge-in and end-of-turn, with a reproducible synthetic benchmark that also shows where it fails.
- [live-hindi-english-stt](https://github.com/ByteTrooper/live-hindi-english-stt): real-time Hindi + English speech-to-text web app (FastAPI, WebSocket, faster-whisper on CPU) with a transcript dashboard.
- [langgraph-voice-agent-demo](https://github.com/ByteTrooper/langgraph-voice-agent-demo): a voice-agent turn loop as a LangGraph graph with guardrails, slot filling and replies in English, Hindi and Telugu.
- [llm-tool-calling-eval](https://github.com/ByteTrooper/llm-tool-calling-eval): a dependency-free harness that scores whether an LLM calls the right tool with the right arguments on multilingual turns.
- [mcp-notes-server](https://github.com/ByteTrooper/mcp-notes-server): a Model Context Protocol notes server in the standard library only, to show what MCP looks like on the wire.

## Stack

Python, FastAPI, LangGraph, MCP, RAG, Redis, PostgreSQL, Docker, Kubernetes, AWS.

## Contact

[LinkedIn](https://www.linkedin.com/in/krishna-harshith-a4a11120a) · [Email](mailto:harshithchowtapalli@gmail.com)
