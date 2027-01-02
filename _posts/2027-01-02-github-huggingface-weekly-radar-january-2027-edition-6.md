---
title: "GitHub & Hugging Face Weekly Radar – January 2027 (Edition 6)"
date: 2027-01-02 21:00:00 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 6: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 26 December 2026–2 January 2027 — agent-made game art, TinyASR and a 2.66T base model."
image:
  path: /assets/img/posts/open-source-ai-radar-jan-2027.webp
  alt: "Open Source and AI Radar cover for January 2027 edition 6, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to edition 6 of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 2 January 2027.** This edition covers **26 December 2026–2 January 2027**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 2 January 2027". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such. Benchmark figures quoted from READMEs and model cards are the creators' own claims unless stated otherwise. Where a fact is not disclosed by the source, this article says so instead of guessing.

[Edition 5](/posts/github-huggingface-weekly-radar-december-2026-edition-5/) was about agent skills becoming infrastructure. The first week of 2027 shows where those skills are going: into game art, launch films, documents and red-team work. On the model side the spread is extreme even by this series' standards — Telegram's TinyASR does speech recognition in about 30 MiB per language on a phone, while River-1-Base is a 2.66-trillion-parameter base model whose weights alone are 5.32 TB. Both trended in the same week.

---

## A. GitHub Trending Projects

The ten projects below come from this week's GitHub Trending chart. Two projects covered in [edition 5](/posts/github-huggingface-weekly-radar-december-2026-edition-5/) that trended again — Horizon and reverse-api-engineer — are not repeated here. A few picks are established projects trending again on the strength of new releases; that is stated plainly in each entry rather than dressed up as a discovery.

### 1. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)

**By:** 0x0funky · **Language:** Python · **Stars:** 17,080 · **Forks:** 1,377 · **License:** MIT

**The problem it solves.** Indie game developers can now get code from a coding agent, but consistent 2D art — characters, animation frames, tilemaps — is still the bottleneck.

**What it does.** Agent Sprite Forge is a pack of agent skills that make 2D game assets from a text request in a style you choose: pixel-art characters, animation moves (idle, run, attack, hurt) derived from one approved still, 8-direction sprites, tilemaps with collision, icons, props and effects, and even whole playable browser games as single HTML files. Exports cover PNG frames and spritesheets with timing, Aseprite, Godot 4, Unity and Tiled, plus WebM/MP4 clips. The README notes it reached GitHub Trending #1 repository of the week on 1 January 2027, inside this coverage window.

**Use cases.** Game-jam art, prototypes that need real sprites instead of coloured boxes, tilemaps for Godot/Tiled projects.

**Getting started:**

```bash
npx skills add 0x0funky/agent-sprite-forge -g --skill "*" -a claude-code codex
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Note the honest requirement: a signed-in Codex, Grok or Antigravity CLI does the painting — Claude Code alone cannot paint and needs one of them beside it. No API key is needed; one AI subscription is enough. Clips need FFmpeg 5.1+.

**A caution worth repeating:** MIT covers the repository's code and docs, not the pictures you generate — those are subject to your AI provider's terms, and the README itself says not to trace or prompt for characters or people you do not own.

**Why it is trending.** "Your coding agent can now make the game *and* the art" is a demo every indie developer understands in five seconds (my analysis).

### 2. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

**By:** OpenDataLab · **Language:** Python · **Stars:** 91,195 · **Forks:** 7,316 · **License:** MinerU Open Source License (based on Apache 2.0 with additional conditions — not plain Apache-2.0)

**The problem it solves.** Real documents are PDFs, scans and Office files; LLM pipelines want clean Markdown or JSON with tables, formulas and figures intact.

**What it does.** MinerU parses PDF/OFD, images and scans (OCR), Microsoft and WPS Office, OpenDocument, Apple iWork, RTF, CSV/TSV, LaTeX, EPUB and web documents into Markdown and structured JSON, extracting text, tables, formulas and figures with page/block citations. The current README touts MinerU 4.5 with four parsing tiers (flash, basic, standard, advanced), an agent Skill, a CLI, a Python SDK (`from mineru import parse`), an optional WebUI and multilingual full-text search. Its OmniDocBench score of 95.71 is the project's own reported figure. This is an established project (created February 2024) trending again on new releases, not a new discovery.

**Use cases.** RAG ingestion, document QA, converting research papers and reports into LLM-ready text.

**Getting started** (Python 3.11 to <3.15):

```bash
pip install uv
uv venv .mineru --python 3.12
uv pip install -U "mineru>=4.0,<5"
mineru-kit parse document.pdf -o document.md --tier standard
```

The base package supports local CPU inference; GPU acceleration is available on compatible NVIDIA/AMD/Intel hardware and Apple Silicon. Models download on first use.

**Why it is trending.** Every agent workflow eventually hits a PDF, and MinerU keeps shipping tiers for everything from a laptop to a high-throughput server (my analysis).

### 3. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**By:** BitterSecurity · **Language:** Python · **Stars:** 34,978 · **Forks:** 6,190 · **License:** Apache-2.0

> **Returning from Edition 3** — stars grew from 11,217 to 34,978 in three weeks, which is why it earns a second appearance on the Radar.

**The problem it solves.** Red-team exercises are expensive, episodic and hard to repeat — so many teams test their defences once a year, if at all.

**What it does.** Decepticon is an autonomous red-team agent that executes attack chains — reconnaissance, exploitation, privilege escalation, lateral movement and command-and-control — through specialist sub-agents for assessment, research, Active Directory, cloud and smart contracts. It runs sandboxed with scope-derived network policy, offers an MCP server for Claude Code/Codex and a pip SDK, and works with local Ollama models or hosted providers. The README claims 102 of 104 XBOW validation challenges in the vendor's own published evaluation, with vulnerability-tag hints given — a self-published, hint-assisted figure, so read it as such.

**Use cases.** Authorised red-team exercises, repeatable attack-path validation, security training in a lab.

**Getting started** (Docker with Compose v2 must be running first):

```bash
curl -fsSL https://decepticon.red/install | bash
decepticon onboard
decepticon
```

**A caution worth repeating:** this is an offensive-security tool. The README repeatedly states it must only be used with explicit written authorisation from the system owner. That rule is not optional.

**Why it is trending.** Edition 5 had NVIDIA's garak for red-teaming LLMs; this week the chart has an agent that red-teams networks. The pattern is the same — agents are being pointed at security work from both sides (my analysis).

### 4. [shinyobjectz/raea](https://github.com/shinyobjectz/raea)

**By:** shinyobjectz · **Language:** TypeScript · **Stars:** 10,824 · **Forks:** 759 · **License:** FSL-1.1-ALv2 (source-available: use it for anything except a competing product; each version becomes Apache 2.0 after two years)

**The problem it solves.** Programmatic video — ads, explainers, motion graphics — usually means slow renders and a heavy toolchain.

**What it does.** Raea (Render Anything Engine) renders videos, motion graphics, 3D and games from TypeScript scenes built with Solid and Three.js, on your own GPU, across macOS, Linux and Windows. It includes agent-driven editing, a browser workspace (`raea serve`) with version grids, transcript-based cutting and captions, a render cache that reuses work across variants, optional ray tracing, a music/Foley SDK and MCP integration. Its headline benchmark — 12 ads in 36.5 seconds versus 12 minutes 8 seconds for Remotion on an M5 Pro — is vendor-measured.

**Use cases.** Ad variants at scale, product films, motion graphics generated by a coding agent.

**Getting started** (macOS Apple silicon / Linux x86_64):

```bash
curl -fsSL https://raea.io/install | sh
```

Linux needs system FFmpeg and sound libraries; GPU use needs existing NVIDIA/Vulkan drivers.

**A caution worth repeating:** the licence is the story. FSL is not OSI open source at release and bans competing products — fine for most users, but do not call it plain "open source" without the qualification.

**Why it is trending.** It is genuinely new (created October 2026), and "tell your AI what to make, rendered on your GPU" lands exactly where agent-made media is heading (my analysis).

### 5. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

**By:** Panniantong · **Language:** Python · **Stars:** 132,552 · **Forks:** 11,907 · **License:** MIT

**The problem it solves.** AI agents are blind to most of the live internet unless you wire up a paid API for every platform.

**What it does.** Agent Reach is one CLI that gives an agent read-and-search access to 14 channels in the open-source version — including Bilibili, GitHub, YouTube (with subtitles and transcription), Reddit, LinkedIn and Xiaohongshu — with Twitter/X, Facebook and Instagram marked experimental. It is read-only by design: no posting, commenting, liking or DMs. A paid hosted cloud version with more sources is promoted alongside the open-source release.

**Use cases.** Research agents that need current posts and videos, trend monitoring, gathering sources without per-platform API fees.

**Getting started:** the README's primary route is to have your agent install it from the repository's install guide; the direct command given in its anti-scam section is:

```bash
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
```

**Cautions worth repeating:** several channels reuse your logged-in browser session (kept locally), which carries platform terms-of-service and account-restriction risk — the README itself recommends a secondary account. It also warns that the PyPI package named `agent-reach` is **not** this project, and that lookalike domains and any crypto token using the name are scams.

**Why it is trending.** "Give your agent eyes, zero API fees" is a one-line pitch with a huge audience, and the star count shows it (my analysis).


### 6. [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)

**By:** anhao · **Language:** TypeScript · **Stars:** 14,179 · **Forks:** 3,525 · **License:** MIT for the code only (the reference images are **not** MIT — see below)

**The problem it solves.** Character artists generating with AI struggle to keep a character consistent across poses, outfits and portraits.

**What it does.** This is an AI character-reference workbench and ComfyUI plugin: a gallery the README counts at 1,000 original character sheets (three-view plus outfit breakdown), 1,439 poses with white-model and depth maps, 3,224 costumes and 1,499 portraits, with a web Studio that combines portrait, costume and pose and assembles the prompt. Generation runs through your own Gemini, GPT Image, Qwen, Doubao or PixAI API keys, or a local ComfyUI install via four native custom nodes. There is also a zero-install remote MCP endpoint, and the UI runs in Chinese, English, Thai and Korean.

**Use cases.** Consistent character sheets for comics and games, pose/depth references for ComfyUI workflows.

**Getting started** (ComfyUI plugin):

```bash
cd /path/to/ComfyUI/custom_nodes
git clone --depth 1 https://github.com/anhao/ai-pose-gallery-zh.git
```

**Cautions worth repeating:** the gallery contains adult pose and costume categories, hidden behind a default SFW mode — keep that mode on for general use. And the MIT licence covers only the frontend, plugin and scripts; the pose, costume and portrait images belong to their original artists, are reference-only, and must not be repackaged or resold.

**Why it is trending.** Character consistency is the unsolved problem of AI image workflows, and a ready-made reference library plus ComfyUI nodes is immediately usable (my analysis).

### 7. [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)

**By:** OpenBMB · **Language:** Python · **Stars:** 47,398 · **Forks:** 5,348 · **License:** Apache-2.0 (code and weights; commercial use stated)

**The problem it solves.** Most text-to-speech still sounds like a robot reading a form, and expressive voice design usually means a paid API.

**What it does.** VoxCPM2 is a tokenizer-free text-to-speech model — a diffusion-autoregressive design on a MiniCPM-4 backbone — with 2B parameters, trained on a claimed 2M+ hours, covering 30 languages including Hindi. You can design a voice from a text description, clone a voice from short reference audio, and stream 48 kHz output; the README claims a real-time factor around 0.3 on an RTX 4090. It ships a CLI, a web demo, fine-tuning (SFT/LoRA) and an on-device route.

**Use cases.** Narration, voice interfaces, dubbing drafts, accessibility read-aloud in 30 languages.

**Getting started** (Python 3.10 to <3.13, PyTorch 2.5+, CUDA 12+ for GPU):

```bash
pip install voxcpm
```

**A caution worth repeating:** voice cloning can be misused. The README forbids impersonation, fraud and disinformation and recommends marking AI-generated audio as such. Only clone voices you have the right to use.

**Why it is trending.** OpenBMB had a strong week overall — its MiniCPM-o-5.5 model is in Section B below — and permissively licensed, multilingual TTS keeps drawing builders (my analysis).

### 8. [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

**By:** ByteDance · **Language:** not disclosed in the sources fetched (the project uses Python 3.12+ and Node.js 22+) · **Stars:** 88,760 · **Forks:** 12,734 · **License:** MIT

**The problem it solves.** Chat agents answer questions; long tasks — research, coding, producing a deliverable over minutes to hours — need an agent that can plan, remember, run code safely and report back.

**What it does.** DeerFlow 2.0 is a long-horizon "SuperAgent" harness built on LangGraph and LangChain: sub-agents, long-term memory, sandboxed execution with its own filesystem, skills, MCP tools, browser control, scheduled tasks, and messaging gateways for Feishu, Slack, Telegram, Discord and DingTalk. It is model-agnostic — any OpenAI-compatible API works, with 100k+ context, reasoning and strong tool use recommended. Version 2 is a ground-up rewrite with no shared code with the original deep-research framework.

**Use cases.** Deep-research reports, coding tasks that run for an hour, scheduled briefings delivered to a chat app.

**Getting started** (Docker recommended):

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
make setup
make docker-init
make docker-start
```

**A caution worth repeating:** DeerFlow can execute commands and read/write files, runtime tool approval is disabled by default, and gateway admin access effectively means host code execution. The README designs it for local, trusted environments — read its security notice before exposing it beyond localhost.

**Why it is trending.** The harness layer — memory, sandboxes, sub-agents, gateways — is where agent frameworks are competing now, and ByteDance shipping one in the open gets attention (my analysis).

### 9. [NVIDIA/warp](https://github.com/NVIDIA/warp)

**By:** NVIDIA · **Language:** Python · **Stars:** 9,140 · **Forks:** 906 · **License:** Apache-2.0

**The problem it solves.** Physics simulation and robotics code is slow in Python and painful to write in CUDA.

**What it does.** Warp JIT-compiles Python functions into CPU and GPU kernels, with differentiable kernels that plug into PyTorch, JAX and Paddle pipelines, plus primitives for physics simulation, robotics and geometry processing. Examples cover core, geometry, finite-element, optimisation and interop topics, with tutorial notebooks. This is mature NVIDIA infrastructure (created 2022) trending again, not a new project — and it pairs naturally with this week's simulation dataset in Section C.

**Use cases.** Differentiable physics, robot simulation, geometry processing inside ML pipelines.

**Getting started** (Python 3.11+):

```bash
pip install warp-lang
```

CUDA acceleration needs a Turing-generation (sm_75) or newer GPU; macOS on Apple Silicon runs CPU-only.

**Why it is trending.** Physical AI is pulling simulation tooling into the mainstream of ML, and Warp is one of the bridges between Python and the GPU (my analysis).

### 10. [soxoj/maigret](https://github.com/soxoj/maigret)

**By:** soxoj · **Language:** Python · **Stars:** 44,271 · **Forks:** 3,663 · **License:** MIT

**The problem it solves.** Checking where a username appears across the web — for OSINT research, brand protection or investigating impersonation — is manual work across thousands of sites.

**What it does.** Maigret searches a username across a claimed 30,000+ sites (the default run checks the top 500 by traffic; a flag scans all), extracts profile information and links, recurses into discovered IDs, and produces reports in HTML, PDF, XMind, JSON, CSV and Neo4j formats, with a web UI and graph view. It supports Tor, I2P and proxies, needs no API keys for core search, and offers an optional AI summary via an OpenAI-compatible API. Another established project (created 2020) that keeps trending because it keeps being maintained.

**Use cases.** OSINT investigations, checking your own username footprint, impersonation and brand monitoring.

**Getting started** (Python 3.10+):

```bash
pip install maigret
maigret YOUR_USERNAME
```

**A caution worth repeating:** this builds a dossier on a person from a username. The README limits it to educational and lawful purposes and makes the user responsible for privacy-law compliance (GDPR, CCPA). False positives happen — the README suggests testing with a non-existent username first. Use it on yourself, or where you have a lawful basis.

**Why it is trending.** OSINT tooling has a permanent audience, and 30,000-site coverage with a graph report is a strong demo (my analysis).

---

## B. Trending Hugging Face Models

Five picks favour new arrivals and task variety over quantisations of models already covered: on-device speech recognition, a full-duplex omni model, a 2.66T base model, an agentic multimodal flash model, and a mobile image model.

### 1. [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)

**By:** TelegramMessenger · **Task:** automatic speech recognition (streaming, multilingual, on-device) · **Parameters:** not disclosed on the card · **License:** Apache-2.0 (trained primarily on YODAS v3, CC BY 3.0) · **Likes:** 4,496 · **Downloads:** 391,379

The week's runaway #1 on the trending chart, by a wide margin. TinyASR is a lightweight speech-recognition library with quantized INT4 Zipformer/Zapformer models for 75 languages at roughly 30–38 MiB per model and about 120 MiB of RAM. It streams, then runs a higher-accuracy full-context second pass, and adds punctuation, capitalisation, word timestamps, paragraph splitting, voice-activity detection, end-of-turn detection and spoken-language identification. Card-reported figures include a new English model on 2 January 2027 claimed 25% more accurate, English FLEURS WER/CER of 5.8/2.4, and Hindi FLEURS 9.2/3.6 — the publisher's own numbers.

**Practical applications.** Offline voice notes and transcription on phones, privacy-first dictation, browser speech input via WebAssembly.

**Hardware.** Documented for mobile, desktop and browser (WebAssembly), with ARM NEON and x86 AVX paths. No GPU needed — that is the point.

**Try it:**

```bash
hf download TelegramMessenger/TinyASR models/en.tzf.gz --local-dir .
```

### 2. [openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5)

**By:** OpenBMB · **Task:** any-to-any (live video and audio in; speech, reasoning and tool use out) · **Parameters:** 35B total, 3B active per token (card-reported; safetensors total 35,944,829,138) · **License:** Apache-2.0 · **Likes:** 1,153 · **Downloads:** 11,573 · **Released:** 28 December 2026 (Hub repository created)

A native full-duplex omni-modal agent model: it continuously processes live video and audio while speaking, reasoning and executing tools, with barge-in support — you can interrupt it mid-sentence, like a person. The card reports scores of 76.6 on Omni-StreamingEval and 86.4 on FDB v1.5, and an optimised on-device route claiming memory down from 42.4 to 7.58 GiB with real-time performance on an M4 iPad; all creator-reported. Context length is not disclosed on the card.

**Practical applications.** Voice agents that watch and listen, desktop assistants, real-time multimodal interaction research.

**Hardware.** Documented serving uses NVIDIA GPUs (vLLM, SGLang-Omni, llama.cpp-omni routes are listed), with GGUF/GPTQ/AWQ/INT4 variants published separately; no explicit BF16 VRAM minimum is stated on the card. It requires `trust_remote_code=True` — review the custom code before running it.

**Try it:**

```bash
minicpmo-serve --model-path openbmb/MiniCPM-o-5_5 --host 0.0.0.0 --port 8000 --device cuda --dtype bfloat16 --api-key secret
```

### 3. [riverai-org/River-1-Base](https://huggingface.co/riverai-org/River-1-Base)

**By:** riverai-org · **Task:** text generation (pretrained base model — explicitly not instruction-tuned or chat) · **Parameters:** 2.66T total, 52.8B active per token (card-reported) · **License:** River Open Model License Agreement (see the repository LICENSE — not Apache) · **Likes:** 477 · **Downloads:** 944 · **Released:** 31 December 2026 (Hub repository created)

The scale story of the week. River-1-Base is a sparse mixture-of-experts foundation model — 1,536 routed experts, top-16 per token, plus Engram conditional-memory layers — with a native 1,048,576-token context, trained on a card-reported 15.42T tokens. The weights are 254 safetensors shards totalling 4,957.64 GiB (5.32 TB). As a base model it completes raw documents and code; it does not follow chat instructions, and the card is explicit about that.

**Practical applications.** Foundation-model research, fine-tuning starting points for teams with serious infrastructure, architecture study.

**Hardware.** Datacentre only, and then some: the Engram tables alone are 437.1 GiB designed for host CPU DRAM, with the remaining weights around 1.71 TiB packed for GPU HBM across expert parallelism. The card warns against relying on a single node's `device_map="auto"` for full serving.

**Try it** (the documented loading pattern; note the hardware warning above):

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

repo = "riverai-org/River-1-Base"
tokenizer = AutoTokenizer.from_pretrained(repo, trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained(repo, trust_remote_code=True, dtype="auto", device_map="auto")
```

### 4. [Agnes-AI/Agnes-3.1-Flash](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash)

**By:** Agnes-AI · **Task:** image-text-to-text (text, image and video frames in; reasoning, coding, tool calling) · **Parameters:** ~42B language model, ~4.4B activated per token, plus a 20B n-gram embedding table (card-reported; safetensors total 63,622,313,235) · **License:** Apache-2.0 · **Likes:** 368 · **Downloads:** 1,552 · **Released:** 31 December 2026 (Hub repository created)

A sparse-MoE vision-language model with a configured 1,048,576-token context, selectable reasoning effort and native tool calling. Card-reported scores include DeepSWE 1.1 at 73.45 and GPQA-Diamond at 85.86 from its own harness. The card is unusually honest about limits: the 1M context is a configuration limit, not benchmarked at every length or modality, and comparator scores use different settings.

**Practical applications.** Agentic coding, long-document and video-frame understanding, tool-using assistants.

**Hardware.** Documented at roughly 84 GB of GPU memory for BF16 weights before KV cache — one 180 GB card or two 80 GB cards — plus about 41 GB of host memory for the n-gram table and at least 130 GB of storage.

**Try it:**

```python
import torch
from transformers import AutoModelForCausalLM, AutoProcessor

model_path = "/path/to/Agnes-3.1-Flash"
processor = AutoProcessor.from_pretrained(model_path, trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained(model_path, trust_remote_code=True, dtype=torch.bfloat16, device_map="auto")
```

### 5. [ByteDance/DreamLite2](https://huggingface.co/ByteDance/DreamLite2)

**By:** ByteDance · **Task:** text-to-image (generation plus instruction-guided image editing) · **Parameters:** 0.39B (card-reported; safetensors total 387,136,096) · **License:** CC BY-NC 4.0 — **commercial use not permitted** · **Likes:** 226 · **Downloads:** 0 (Hub API figure on the research date) · **Released:** 30 December 2026 (Hub repository created)

The small-model counterpoint: a compact hybrid diffusion transformer that unifies text-to-image generation with single- and multi-image instruction editing, designed for mobile devices. The main branch is the Mobile variant (4 steps, no classifier-free guidance); a Base branch runs 20 steps with guidance. The card publishes no benchmark numbers, and resolution is not disclosed.

**Practical applications.** On-device image generation and editing experiments, mobile creative tools (non-commercial under this licence).

**Hardware.** Positioned for on-device/mobile use; specific device, RAM or VRAM requirements are not disclosed on the card.

**Try it:**

```bash
hf download ByteDance/DreamLite2 --local-dir models/DreamLite2-mobile
python infer_mobile.py --prompt "a corgi astronaut"
```

---

## C. Trending Hugging Face Datasets

### 1. [nvidia/simready-assets](https://huggingface.co/datasets/nvidia/simready-assets)

**By:** NVIDIA · **License:** CC BY 4.0 · **Likes:** 3,467 · **Downloads:** 3,843,698 · **Access:** open

> **Returning from Edition 1** — it was that edition's most interesting dataset, and at 3.84M downloads it is still one of the most-pulled datasets on the Hub.

**What it is.** The week's clear #1 dataset by trending score: NVIDIA's open SimReady asset library — simulation-ready 3D assets in USD format, curated for physical-AI and robotics simulation. Individual assets carry textures, materials and physics payloads for engines including MuJoCo, Newton and PhysX. It is the data-side companion to this week's NVIDIA Warp pick: Warp simulates, SimReady gives it a world to simulate in.

**Size and format.** 3,285 assets, 506 GB total file size on the card, primarily USD/USDA with textures and JSON metadata. No train/test splits are documented — this is an asset library, not a tabular training set. The dataset viewer is disabled.

**Use cases.** Robotics and warehouse simulation, synthetic-data generation, digital-twin scenes.

**Access:** no download snippet is documented on the card, and at 506 GB you should download selectively — pick the assets you need from the repository file list rather than cloning everything. Attribution is required under CC BY 4.0.

### 2. [WaltonFuture/Riemann-8K-SFT](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT)

**By:** WaltonFuture · **License:** MIT · **Likes:** 277 · **Downloads:** 2,736 · **Access:** open

**What it is.** Supervised fine-tuning data for Lean 4 theorem proving, built from a formalisation of the Riemann hypothesis: 4,139 theorems turned into 4,782 exercises, each pairing a teacher model's reasoning with a formal answer that Lean verified in the original context. The card reports that fine-tuning on it more than doubled mean pass@1 for three different base models across four external benchmarks — creator-reported, with the full table on the card.

**Size and format.** 8,058 examples in a single `train` split (`train.messages.jsonl`, about 814 MB of storage), each a system/user/assistant conversation. Exercise types range from whole-proof and hinted-proof to proof repair.

**Use cases.** Training only: SFT for formal theorem proving. There is no validation or test split, and the card warns that a random row split leaks — 2,561 exercises have multiple solutions, so split by theorem, not by row. Note also that 1,620 examples exceed 32,768 tokens with the Qwen tokenizer; the authors packed 131,072-token blocks.

**Access:**

```python
from datasets import load_dataset

rows = load_dataset("WaltonFuture/Riemann-8K-SFT", split="train", streaming=True)
row = next(iter(rows))
```

### 3. [YiMu-VidGen/CodeWorld-Bench](https://huggingface.co/datasets/YiMu-VidGen/CodeWorld-Bench)

**By:** YiMu-VidGen · **License:** other (no standard named licence is disclosed; the card grants no blanket redistribution licence) · **Likes:** 75 · **Downloads:** 1,749 · **Access:** open · **Released:** 29 December 2026 (Hub repository created)

**What it is.** A benchmark for code-to-video pipelines: each of its 49 settings pairs a request and opening frame with two reference guides — an untextured "white" render and a textured render — produced from an executable 3D program. You can compare video generators against the fixed guides, or ask a coding agent to build the scene from the same starting point. Scoring separates *task* (did the video follow the request?) from *fidelity* (did it follow the guide?), which is a genuinely useful distinction.

**Size and format.** 49 settings across 48 scenes, shots of 5–15 seconds at 24 fps, 376 MB of evaluation inputs plus 63 MB of optional worked examples. No train/test splits — this is evaluation data, shared for research and evaluation.

**Use cases.** Benchmarking text-to-video generators on camera motion and scene consistency; evaluating coding agents on 3D scene construction. Keep the scoring criteria and worked examples out of the generation environment, per the card's protocol.

**Access** (Python 3.11+, FFmpeg required):

```bash
git clone --single-branch --branch main --depth 1 https://github.com/YiMu-VidGen/CodeWorld-Bench.git
cd CodeWorld-Bench
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m cwbench download data
python -m cwbench verify data
```

---

## D. Weekly Highlights

**Most interesting GitHub project: [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge).** It topped the weekly chart because it closes a real gap: coding agents could already write your game, and now a skill pack makes the art, the animation and the tilemaps too, with exports to the engines people actually use. Honourable mention: shinyobjectz/raea, for agent-made video rendered on your own GPU — with the licence caveat noted above.

**Most useful AI model: [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR).** River-1-Base is the week's spectacle at 2.66T parameters, but TinyASR is the model most readers could run tonight: 75 languages, ~30 MiB per language, Apache-2.0, on a phone, offline. That combination is why it is #1 on the chart by a wide margin.

**Most interesting dataset: [WaltonFuture/Riemann-8K-SFT](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT).** Verified formal proofs as SFT data, with honest leakage warnings and a reported doubling of pass@1 across three base models. Small, sharp and immediately trainable — the opposite of the 506 GB asset library that shares this section, and both are valuable for opposite reasons.

**The trends to take away (my analysis):**

1. **Skills are moving from code into craft.** Game art, launch films, document parsing and character references all trended as agent skills this week. [Edition 5](/posts/github-huggingface-weekly-radar-december-2026-edition-5/) called skills the new app store; edition 6 suggests the store's best-selling aisle is creative production.
2. **The model spread is now absurd — and that is healthy.** A 30 MiB speech model and a 5.32 TB base model trended in the same week. Capability per gigabyte for the edge, raw scale for the datacentre, and honest cards increasingly state which one they are.
3. **Simulation is becoming a data problem.** NVIDIA Warp, 3,285 SimReady USD assets and a code-to-video benchmark in one week: physical AI needs worlds, physics and ways to score both, and the open ecosystem is building all three in public.

**What to explore next week.** Make a tiny game with agent-sprite-forge, or run TinyASR on your own voice notes and compare it with your phone's built-in transcription. If you ship documents into an LLM, benchmark MinerU against your current parser on your ugliest PDF. And if you train small models, Riemann-8K is a ready-made formal-reasoning experiment — split by theorem. For the previous week's picks, see [edition 5](/posts/github-huggingface-weekly-radar-december-2026-edition-5/), and for where the skills wave started, [edition 4](/posts/github-huggingface-weekly-radar-december-2026-edition-4/).

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 7 arrives next Saturday.*
