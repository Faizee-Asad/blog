---
title: "GitHub & Hugging Face Weekly Radar – December 2026 (Edition 4)"
date: 2026-12-19 21:00:00 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 4: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 13–19 December 2026 — agent skills everywhere, DeepSeek V4.1 Flash and Mistral 5 Nano."
image:
  path: /assets/img/posts/open-source-ai-radar-dec-2026-edition-4.webp
  alt: "Open Source and AI Radar cover for December 2026 edition 4, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to edition 4 of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 19 December 2026.** This edition covers **13–19 December 2026**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 19 December 2026". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such.

If edition 3 was about running big models on ordinary hardware, this week is about **teaching agents how to behave**. OpenAI published its Codex plugin examples, Google published Gemini skills, a Claude Code best-practice course sits near the top of the chart, and the most-starred project here is a single prompt that tells your agent to write less code. Underneath that, the model race kept moving: DeepSeek refreshed its Flash line, Mistral previewed a 95B model that activates only about 7B parameters, and a 27B model squeezed into a 6 GB file shows how far compression has come.

---

## A. GitHub Trending Projects

The ten projects below come from this week's GitHub Trending chart. Projects already covered in [edition 3](/posts/github-huggingface-weekly-radar-december-2026-edition-3/) that trended again — Decepticon, context-mode, LangBot and Magnitude — are not repeated here.

### 1. [openai/plugins](https://github.com/openai/plugins)

**By:** OpenAI · **Language:** JavaScript · **Stars:** 12,228 · **Forks:** 1,440 · **License:** not disclosed in the repository at research time

**The problem it solves.** Every agent platform invents its own plugin format, so the first question for a builder is always "what does a good one actually look like?"

**What it does.** This is OpenAI's curated collection of Codex plugin examples. Each plugin lives under `plugins/<name>/` with a required `.codex-plugin/plugin.json` manifest and optional `skills/`, `.app.json`, `.mcp.json`, `agents/`, `commands/` and `hooks.json`. Highlighted examples include Figma, Notion, and builders for iOS, macOS, web and Expo apps, plus Netlify, Remotion and Google Slides.

**Use cases.** A reference template for building your own Codex plugin, and ready-made skill/MCP bundles for design and app development.

**Getting started.** No install command is documented in the README; start by reading a plugin folder that matches your stack and copying its structure.

**Why it is trending.** When the platform owner publishes the examples, everyone building on the platform reads them (my analysis).

### 2. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**By:** shanraisshan · **Language:** HTML · **Stars:** 73,991 · **Forks:** 7,174 · **License:** MIT

**The problem it solves.** Claude Code has many moving parts — subagents, commands, skills, hooks, MCP servers, memory files — and most people use a fraction of them, badly organised.

**What it does.** A reference and course for Claude Code primitives: subagents, commands, skills, workflows, hooks, MCP servers, plugins, settings, memory (`CLAUDE.md`/`AGENTS.md`), checkpointing and context management. It includes an orchestration workflow (Command → Agent → Skill), development-workflow comparisons, skill and agent collections, and 84 tips and tricks.

**Use cases.** Learning agentic engineering properly, structuring your `CLAUDE.md`, and assembling your own workflow from proven pieces.

**Getting started.** Read it as a course first; the README's demo is to run `claude` and then `/weather-orchestrator`.

**Why it is trending.** At nearly 74K stars, "how do I use my coding agent well" has become a genre of its own (my analysis).

### 3. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

**By:** Ray-lea · **Language:** Rust · **Stars:** 27,248 · **Forks:** 920 · **License:** AGPL-3.0

**The problem it solves.** The built-in Windows Task Manager is slow and shallow: it tells you a process is busy, but not why, since when, or what it is holding open.

**What it does.** Argus is a modern Windows Task Manager replacement built with Rust and GPUI Kit, calling native Windows APIs. It offers app/tree/list process views with search and kill-tree, per-core CPU frequency/temperature/power, disk SMART data, GPU stats, 30-day resource history replay, file-occupancy lookup, connection and port views, and service/startup management — with no usage telemetry. The README claims page switches in 28–52 ms against the system tool's 127–871 ms; those are the project's own figures.

**Use cases.** Replacing Task Manager, diagnosing resource leaks and file locks, and answering "what was busy at 3 AM?"

**Getting started.** Download from GitHub Releases or the official site; it needs Windows 10 22H2 or later (x64 or ARM64) with a DirectX 11 GPU.

**Why it is trending.** A native, fast, information-rich system tool is catnip for Windows power users (my analysis).

### 4. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

**By:** Nous Research · **Language:** Python · **Stars:** 274,476 · **Forks:** 62,706 · **License:** MIT (per README)

**The problem it solves.** Most agents forget everything between sessions, so every task starts from zero and the same mistakes repeat.

**What it does.** Hermes Agent is a self-improving agent with a built-in learning loop: it creates skills from experience, improves them in use, keeps persistent memory, and searches past sessions with FTS5. It has a full terminal UI, a messaging gateway (Telegram, Discord, Slack, WhatsApp, Signal), scheduled automations, subagent delegation, and terminal backends from local and Docker to Modal and Daytona. It works with any model provider; switch with `hermes model`.

**Use cases.** An always-on personal agent on a cheap VPS, chatting from Telegram while it works on a cloud VM, and daily reports or nightly audits on a schedule.

**Getting started.**

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
hermes model
```

**Why it is trending.** At 274K stars it is the most-starred project in this section, and "the agent that grows with you" is a promise people clearly want kept (my analysis).

### 5. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

**By:** shiyu-coder · **Language:** Python · **Stars:** 50,256 · **Forks:** 8,253 · **License:** MIT

**The problem it solves.** Language models learn from text; financial markets speak in candlesticks. Until recently there was no foundation model pre-trained on that language.

**What it does.** Kronos is a family of decoder-only foundation models for financial candlesticks (K-lines), trained on data from over 45 global exchanges. A tokenizer quantizes OHLCV data into hierarchical discrete tokens, and an autoregressive Transformer is pre-trained on those tokens. The open models are Kronos-mini (4.1M parameters), Kronos-small (24.7M) and Kronos-base (102.3M) on Hugging Face; the 499.2M Kronos-large is not open-source. The README notes AAAI 2026 acceptance.

**Use cases.** Probabilistic OHLCV forecasting, batch multi-asset prediction, and fine-tuning on your own market data — the README warns its demo is not a production-ready trading system.

**Getting started.**

```bash
pip install -r requirements.txt
```

then load `NeoQuasar/Kronos-Tokenizer-base` and `NeoQuasar/Kronos-small` and predict with `KronosPredictor`, following the README.

**Why it is trending.** A foundation model for market data, small enough to run anywhere, is exactly the kind of thing both researchers and traders star (my analysis).

### 6. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

**By:** google-gemini · **Language:** Python · **Stars:** 6,927 · **Forks:** 706 · **License:** Apache-2.0

**The problem it solves.** Coding agents write Gemini API code from stale training data — wrong model names, old SDK patterns, deprecated parameters.

**What it does.** A library of agent skills that give coding agents current Gemini API and SDK context: `gemini-api-dev`, `gemini-api-cli`, `gemini-embeddings-rag`, `gemini-live-api-dev` and more. The README reports correct API code in 87% of evals with Gemini 3 Flash and 96% with Gemini 3.1 Pro — the project's own figures. It also carries a disclaimer that it is not an officially supported Google product.

**Use cases.** Building Gemini-powered apps — chat, streaming, function calling, RAG, Live audio/video — with up-to-date best practices inside your agent.

**Getting started.**

```bash
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev
```

Claude Code and Codex plugin routes are also documented.

**Why it is trending.** Skills are becoming how platforms ship documentation to agents, and Google just showed its hand (my analysis).

### 7. [zed-industries/gpui](https://github.com/zed-industries/gpui)

**By:** Zed Industries · **Language:** Rust · **Stars:** 7,935 · **Forks:** 374 · **License:** Apache-2.0 (per README)

**The problem it solves.** Cross-platform UI frameworks usually trade away performance; native frameworks trade away reach. Editor-class apps need both.

**What it does.** GPUI is the GPU-accelerated UI framework behind the Zed editor, now standing on its own. It combines immediate and retained modes, draws with Metal, DirectX 11, wgpu or WebAssembly at 120fps, and uses Flexbox with Tailwind-like styling in Rust — declarative views with explicit state, no virtual DOM. It runs natively on macOS, Windows, Linux and FreeBSD, in the browser via WebAssembly, with iOS experimental. It is pre-1.0, so breaking changes are possible.

**Use cases.** High-performance cross-platform Rust desktop and web apps, especially editor-class interfaces.

**Getting started.**

```bash
cargo new my-app && cd my-app
cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11
cargo run
```

after installing the OS system dependencies and replacing `src/main.rs` with the quick-start example.

**Why it is trending.** Argus above is built on GPUI Kit; the framework and its showcase app trending in the same week is no coincidence (my analysis).

### 8. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

**By:** DietrichGebert · **Language:** JavaScript · **Stars:** 216,432 · **Forks:** 12,728 · **License:** MIT

**The problem it solves.** AI coding agents over-build: new abstractions, new dependencies, hundreds of lines where ten would do.

**What it does.** Ponytail is one prompt — a `SKILL.md`, plus a compact `AGENTS.md` — that makes your agent think like "the laziest senior dev in the room". Before writing code it climbs a ladder: does it need to exist, is it already in the codebase, does the standard library do it, does the platform do it, is a dependency already installed, can it be one line, and only then the minimum that works. It never cuts validation, error handling, security or accessibility. The README's benchmarks (39 tasks, 5 runs) report 53% less code and 26% lower cost — the project's own numbers.

**Use cases.** Cutting over-engineered AI-generated code, reviewing diffs and whole repos with `/ponytail-review` and `/ponytail-audit`.

**Getting started.** In Claude Code: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`. Other agents can copy the `AGENTS.md` or install the skill.

**Why it is trending.** 216K stars for a single prompt file says the pain is real and universal (my analysis).

### 9. [jesdga95/basalt](https://github.com/jesdga95/basalt)

**By:** jesdga95 · **Language:** C++ · **Stars:** 8,528 · **Forks:** 1,392 · **License:** MIT

**The problem it solves.** NVIDIA's Blackwell cards are powerful, but generic inference engines do not always extract what the new architecture offers, and big MoE models still overflow VRAM.

**What it does.** Basalt is a local inference engine optimised for NVIDIA Blackwell, keeping MoE experts that do not fit in VRAM in system RAM, with optional multi-GPU support. Its server speaks both the OpenAI and Anthropic APIs. Listed models include DeepSeek-V4.1-Flash, Qwen4-35B-A3B, Gemma 4 and Muse Glimmer 1.5, with contexts up to 1M tokens per its table.

**Use cases.** Running large MoE models locally on a single Blackwell card, with an OpenAI/Anthropic-compatible local endpoint for your tools.

**Getting started.** Download a prebuilt release, then:

```bash
bin/basalt doctor
bin/basalt serve --config basalt_config.json
```

It requires a Blackwell GPU, the NVIDIA R580+ driver and the CUDA 13 toolkit.

**Why it is trending.** Edition 3's local-inference wave continues, now specialised per GPU generation (my analysis).

### 10. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**By:** koala73 · **Language:** TypeScript · **Stars:** 95,694 · **Forks:** 14,645 · **License:** AGPL-3.0

**The problem it solves.** Geopolitics, conflicts, shipping, markets and country risk are scattered across dozens of feeds; assembling one live picture is a full-time job.

**What it does.** World Monitor is a real-time global intelligence dashboard with a REST API and MCP server: curated news and OSINT, live conflict, maritime, aviation, market, cyber and climate layers on a 3D globe and WebGL map, a Country Instability Index for 31 Tier-1 countries, and local AI via Ollama. There are world/tech/finance/energy variants, a Tauri desktop app, a terminal dashboard, a CLI and SDKs. The hosted version is free with no signup; self-hosting is free under AGPL-3.0.

**Use cases.** Situational-awareness and OSINT monitoring, geopolitics and markets tracking, and giving agents live world context over MCP.

**Getting started.**

```bash
npx worldmonitor
```

for the terminal version, or self-host with the install script in the README.

**Why it is trending.** A one-person project that looks like a newsroom's situation room, now agent-accessible (my analysis).

---

## B. Trending Hugging Face Models

### 1. [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

**By:** DeepSeek-AI · **Task:** image-text-to-text (multimodal, conversational) · **Parameters:** ~763.2B stored parameters in the safetensors files (the card does not state a headline total/active count) · **License:** MIT · **Likes:** 3,976 · **Downloads:** 110,420 · **Released:** 12 December 2026 (Hub repository created)

The top of this week's trending list. This 1214 refresh builds on DeepSeek-V4.1-Flash and the 1017 release: the card says overall performance is on par with open models several times its size, while trailing leading proprietary models. The practical upgrade is parallel tool calling, which cuts tool-call round trips and end-to-end task time. It supports thinking mode with numeric reasoning effort, tool calling, multi-turn conversation and interleaved image content, with a 1M-token context window. Card benchmarks include Terminal-Bench 4.1 at 61.1 and OSWorld V2.1 at 83.3, with the card's own evaluation caveats.

**Practical applications.** Agentic coding and computer-use tasks, long-context document work, and multimodal assistants — where you have the serving hardware or an API.

**Hardware.** Not published on the model card; the safetensors files total about 510 GB, so this is a datacentre-class deployment, not a laptop one.

**Try it:** the card points to the repository's `inference` folder for weight conversion and local inference, and the `encoding` folder for prompt encoding. There is no one-line snippet on the card.

### 2. [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)

**By:** Mistral AI · **Task:** image-text-to-text · **Parameters:** 95.2B total, 6.7B active (card-reported; no safetensors total in the API) · **License:** Mistral 5 Ecosystem Open-Weight License (modified MIT; model-as-a-service or revenue above US$1B needs a separate agreement) · **Likes:** 1,644 · **Downloads:** 15,516 · **Released:** 17 December 2026 (initial release, per card changelog)

Mistral 5 Nano (Preview) is the first model jointly pretrained with NVIDIA through the Nemotron Coalition. It is a mixture-of-experts model — 512 routed experts, top-10 routing, plus a shared expert — pretrained from scratch with multi-token prediction, a 1M-token context, tunable reasoning effort, and roughly 50 supported languages including Hindi. Text and image in, text out, aimed at chat, code, summarisation, translation and agentic workflows.

**Practical applications.** A single-GPU multimodal assistant for copilots and agents, multilingual products, and long-document work.

**Hardware.** The card documents single-GPU serving on 1× H100 or 1× H200 in FP8, via Mistral's vLLM fork.

**Try it:**

```bash
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \
  --tokenizer-mode mistral \
  --config-format mistral \
  --load-format mistral \
  --max-model-len 1048576
```

### 3. [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)

**By:** Meta Superintelligence Labs · **Task:** image-text-to-text (text, image and video in; text out) · **Parameters:** ~29.78B (safetensors total) · **License:** Apache-2.0 · **Likes:** 622 · **Downloads:** 4,645 · **Released:** December 2026

A dense 30B-class multimodal model designed for agentic workflows and coding with efficient local deployment: a dedicated ~1.8B perception encoder, 1M+ token context, and reasoning effort from low to xhigh. This repository is the full-precision BF16 variant; the collection's 4-bit INT4/NVFP4 builds are optimised for 24/32 GB consumer hardware, per the card.

**Practical applications.** A local multimodal agent and coding model that fits serious consumer hardware in quantised form.

**Hardware.** No minimum spec is published for this BF16 repository; the quantised variants target 24/32 GB consumer hardware as noted above.

**Try it:**

```bash
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
```

### 4. [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)

**By:** Loyal AI · **Task:** text generation · **Parameters:** 26.90B (card-reported; GGUF release, so no safetensors total) · **License:** Apache-2.0 · **Likes:** 529 · **Downloads:** 219,511 · **Released:** 16 December 2026 (Hub repository created; card calls it the first checkpoint, still being trained)

The compression story of the week: a 27B-class model (based on Qwen3.8-27B) stored with ternary weights — almost every weight is -1, 0 or +1 — in a single 6.16 GB GGUF file, 8.7× smaller than 16-bit. Context is 262,144 tokens, thinking is on by default, and tool calls are supported. Card benchmarks include IFEval 91.8 and BFCL v3 76.2; those are the project's reported figures.

**Practical applications.** A personal-assistant-class model running on a laptop alongside your other apps, local tool use, and private chat.

**Hardware.** No explicit minimum is published; the weights take 6.16 GB, and both GPU and CPU builds are supported. It needs a patched llama.cpp build, which the card walks through.

**Try it:**

```bash
hf download LoyalAI/loyal-6gb --local-dir loyal-6gb
```

then build the patched llama.cpp and serve with `llama-server` following the card's quick start.

### 5. [apple/FLiTo](https://huggingface.co/apple/FLiTo)

**By:** Apple · **Task:** image-to-3D · **Parameters:** not disclosed · **License:** Apple Machine Learning Research Model license · **Likes:** 492 · **Downloads:** 0 (API value at research time) · **Released:** 14 December 2026 (Hub repository created)

FLiTo — Fast High-Fidelity 3D Generation via Image Supervision — turns one image into 3D Gaussians and meshes in a single step, distilled from the LiTo tokenizer model. The card reports 0.2 seconds per object on an H100 or B200 and 3.2 seconds on a MacBook M5 Max for the 1-step model, averaged over 50 Objaverse objects. Checkpoints range from 3.6 GB to 8.6 GB depending on variant.

**Practical applications.** Product and asset creation for games, AR and e-commerce, and fast 3D prototyping from photos.

**Hardware.** No minimum spec is published; setup is supported on Mac or Linux with an NVIDIA GPU, with the runtimes above.

**Try it:**

```bash
pixi run python demos/flito/fastapi_flito_demo.py --port 8000
```

after setting up the code from the linked GitHub README; checkpoints download automatically.

---

## C. Trending Hugging Face Datasets

### 1. [google/physical-engineerings-last-exam](https://huggingface.co/datasets/google/physical-engineerings-last-exam)

**By:** Google · **License:** CC BY 4.0 (dev tasks) · **Likes:** 915 · **Downloads:** 957,524 · **Access:** gated — request access first

> **Returning from Edition 2** — and still climbing: downloads grew from 784,922 to 957,524 in two weeks, which is why it earns a second appearance on the Radar.

**What it is.** Physical-Engineering's Last Exam (PLE) is a benchmark of long-horizon engineering tasks built by licensed practising engineers across structural, civil, electrical and mechanical engineering. This repository is the 29-task public development set of an 85-task benchmark. The agent works in a realistic project workspace — drawings, specifications, spreadsheets, solver scripts, CAD/BIM or simulation tools — and must produce deliverables: code, calculations, models, schedules, technical reports. Each task has a six-hour limit and no internet beyond model API calls.

**Size and format.** Fewer than 1,000 examples by Hub size category; about 380 MiB of Harbor task folders, Parquet-tagged, with document, tabular and text modalities.

**Use cases.** Evaluation only — applicants must agree not to train, fine-tune or distill on it, and not to redistribute it. It measures whether agents can do real engineering work, not exam questions about engineering.

**Access.** After gated access is granted:

```bash
hf download google/physical-engineerings-last-exam --repo-type dataset --local-dir ple
```

### 2. [harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)

**By:** harness-hub · **License:** mixed per task (check each task's `source_license`) · **Likes:** 761 · **Downloads:** 48,303 · **Access:** open

> **Returning from Edition 3** — downloads jumped from 11,042 to 48,303 in a single week, so it stays on the Radar.

**What it is.** An inventory of 4,923 runnable agent tasks for reinforcement learning — coding, defensive authorisation, knowledge work, business automation, and hard multi-domain terminal environments aligned with Terminal-Bench 4.1. Each task is a Harbor bundle with an instruction, a sandboxed environment, a private grader and, except for held-out tasks, a reference solution.

**Size and format.** 4,923 tasks in four splits (coding 885, cyber 1,000, knowledge work 712, hard 2,326), as a JSON inventory plus materialised task bundles. A public runtime image exists for 4,708 of the 4,923 rows.

**Use cases.** GRPO-style agent RL training where mixed pass/fail tasks give a learning signal. Filter carefully: some rows are quarantined and the 100-task dev panel is held out for evaluation and must be excluded from training.

**Access:**

```python
from datasets import load_dataset

tasks = load_dataset("harness-hub/UltraTerminal", split="all")
reviewed = tasks.filter(lambda row: row["nine_point_qualified"])
```

### 3. [RPGForgeAI/librivox-character-voices](https://huggingface.co/datasets/RPGForgeAI/librivox-character-voices)

**By:** RPGForgeAI · **License:** CC0-1.0 and CC BY 4.0, depending on the clip · **Likes:** 583 · **Downloads:** 22,947 · **Access:** open

**What it is.** 3,713 character-voice reference clips, ready for voice cloning. Each is a single clean 5–30 second mono 24 kHz WAV with the exact transcript. Most come from LibriVox full-cast dramatic readings — volunteers performing characters, not narrating — plus 413 plain reading voices from LibriTTS-R and VCTK. Metadata includes character, gender, age, delivery, pitch, style tags and a one-line voice description; the labels are machine-generated and mostly, not perfectly, accurate.

**Size and format.** 3,713 clips, 18.8 hours of audio, about 3.02 GiB, as AudioFolder WAVs with `metadata.jsonl`.

**Use cases.** Drop-in reference audio for zero-shot voice-cloning TTS (Chatterbox, F5-TTS, XTTS, Fish Speech): game NPCs, character chat, audiobooks. Filtering for `cc0-1.0` gives the public-domain subset; the creator asks that clips not be used to impersonate the volunteer readers.

**Access:**

```python
from datasets import load_dataset

ds = load_dataset("RPGForgeAI/librivox-character-voices", split="train")
```

---

## D. Weekly Highlights

**Most interesting GitHub project: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).** A single prompt file with 216K stars is either a joke or a diagnosis, and I think it is a diagnosis: the scarce skill in agentic coding is no longer generating code, it is refusing to generate code you do not need.

**Most useful AI model: [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview).** 95B of knowledge, 6.7B active, one H100, 1M context, ~50 languages including Hindi. If the preview holds up, that is the shape of practical open models in 2027. The honourable mention is loyal-6gb: a 27B model in 6 GB is the kind of number that changes who gets to run AI locally.

**Most interesting dataset: [google/physical-engineerings-last-exam](https://huggingface.co/datasets/google/physical-engineerings-last-exam).** Six hours, a real project workspace, deliverables graded like work. Benchmarks are finally measuring the thing we actually want agents to do.

**The trends to take away (my analysis):**

1. **Skills are the new documentation.** OpenAI's plugins, Google's Gemini skills, the Claude Code best-practice course and Ponytail all trended together. Platforms now ship knowledge to agents, not just to humans.
2. **Active parameters are the honest number.** Mistral's 95B/6.7B, DeepSeek's Flash line, ternary 27B-in-6GB — the race is capability per watt and per gigabyte, not headline size.
3. **Evaluation is growing up.** A six-hour engineering exam, 4,923 runnable RL tasks with held-out panels — the field is building harder, more honest tests because the easy ones saturated.

**What to explore next week.** Install Ponytail or the Gemini skills into your coding agent and feel the difference in one session. If you have a Blackwell card, Basalt plus a DeepSeek Flash build is a weekend project. And if you build voice features, the LibriVox character voices are the most fun 3 GB on the Hub right now. For the previous week's picks, see [edition 3](/posts/github-huggingface-weekly-radar-december-2026-edition-3/).

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 5 arrives next Saturday.*
