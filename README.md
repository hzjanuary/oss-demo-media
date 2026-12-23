# OSS Demo Media

Authentic screenshots and short screen recordings of eight running software projects. All captures show native terminal or browser pixels from the actual applications, with disposable synthetic data and no credentials or private records. No AI-generated visuals or recreated UI. These are narrow demonstrations, not benchmarks or production-release evidence.

| Project | Screenshot | Animated walkthrough | Capture scope |
| --- | --- | --- | --- |
| RAG Engine | [PNG](rag-engine/overview.png) | [GIF](rag-engine/usage.gif) | Actual redesigned Streamlit workspace/chat UI: local Qdrant and pinned CPU ONNX, synthetic upload, retrieval and citation; screen recording with cursor and action zoom. |
| AI Gateway | [PNG](ai-gateway/overview.png) | [GIF](ai-gateway/usage.gif) | Actual Streamlit Admin developer preview using upstream 1.66.1: synthetic loopback metrics, routing strategy change, reset confirmation (not executed). No live provider or release verification. |
| LLMOps Toolkit | [PNG](llmops-toolkit/overview.png) | [GIF](llmops-toolkit/usage.gif) | Actual XFCE Terminal: FinOps dashboard, synthetic receipt, offline evaluation and terminal monitor. |
| Multi-Agent OS | [PNG](multi-agent-os/overview.png) | [GIF](multi-agent-os/usage.gif) | Actual XFCE Terminal: CLI version, private config initialization, workflow and approval help. No workflow executed. |
| FluxClaw | [PNG](flux-claw/overview.png) | [GIF](flux-claw/usage.gif) | Actual XFCE Terminal: disposable profile, offline doctor and empty SQLite memory; no bot/model call. |
| Open Companion | [PNG](open-companion/overview.png) | [GIF](open-companion/usage.gif) | Actual XFCE Terminal: static preflight using real Docker Compose CLI, not a running daemon, container or bot. |

## Public read-only application demos

| Project | Walkthrough | Capture scope |
| --- | --- | --- |
| GroMind | [GIF](gromind/usage.gif) | Real storefront search, item details, and local cart. No checkout, account, or real order. |
| SmartPharma | [GIF](smartpharma/usage.gif) | Real synthetic inventory dashboard, FEFO risk filter, SKU search and estimated reports. No stock changes or live database. |

Each source repository embeds these media files using a commit-pinned raw URL. Media is maintained separately to preserve source-only repository policies.

The demonstrations were captured in isolated local Linux desktop environments. PNGs are actual window or browser screenshots. Natural holds may be coalesced and captured dropped intervals may repeat real frames. Browser demos use a small white pointer with a dark outline, subtle click feedback at actual interactions, and zoom only on important actions; terminal-only workflows retain the native caret without fabricated mouse clicks.

## Gateway admin-only preview (draft)

The current main-branch admin capture above remains accurate to the existing source. The proposed dark dashboard with five observed-metric charts and admin-only tab layout is a **draft feature preview**, not merged or released. See [PR #10](https://github.com/hzjanuary/ai-gateway-multi-node/pull/10): [screenshot](ai-gateway/admin-preview.png) and [GIF](ai-gateway/admin-preview.gif). The preview uses synthetic loopback traffic; existing security checks still block release.
