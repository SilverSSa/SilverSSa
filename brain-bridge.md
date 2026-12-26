# Brain Bridge — Multi-Agent Desktop Orchestrator *(Private Repository)*

> **Note:** Brain Bridge is a standalone **Python / Tkinter** Windows desktop orchestrator and localhost OpenAI-compatible proxy (`:8090`). It is **completely separate** from ProspectGraph. Source stays private; no API keys, browser profiles, or personal logs are committed.

## Live Workflow States (Actual App Screenshots)

![Brain Bridge Live Workflow States](assets/brain-bridge-overview.png)

### Individual Node States Popping Up Live

| State | Actual Screenshot |
| :--- | :--- |
| **Nano Banana (4K) + Slicer (Neon EH) + ChatGPT Active** | ![Slicer Active](linkedin/03_bb_slicer_active.png) |
| **External Processing Fallback Working (Local Qwen)** | ![External Working](linkedin/03_bb_external_working.png) |
| **Failure Isolated & Handled Cleanly** | ![External Handled](linkedin/03_bb_external_handled.png) |
| **4-Agent Consulting Swarm Council (4/4 Answered)** | ![Swarm Council](linkedin/03_bb_swarm_council.png) |

## What It Connects

- **AnythingLLM** + built-in synced **`Chat`** window (dynamic wrap, inline `S / M / Full` image sizing)
- **Local Qwen (`llama-server :8080`)** for private analysis and **`External Processing`** failure diagnostics
- **ChatGPT Web & Gemini Harness** inside a live 6-stage pipeline graph
- **Google AI Studio** (`Nano Banana 3` for 4K sprite sheets + `Gemini Neon` Slicer into trimmed PNGs)
- **Unity CLI** compile checks and QA v1/v2 verification with timestamped backups before every applied patch
- **Safety & testing:** localhost-only proxy, zero auth/CAPTCHA bypass, **29/29 offline regression tests passing**

[← Back to Profile Overview](README.md)
