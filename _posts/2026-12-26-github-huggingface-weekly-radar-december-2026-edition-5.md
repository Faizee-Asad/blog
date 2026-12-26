---
title: "GitHub & Hugging Face Weekly Radar – December 2026 (Edition 5)"
date: 2026-12-26 21:00:00 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 5: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 20–26 December 2026 — agent skills at scale, Ling-3.3-flash and a 26B model in 4.8 GB."
image:
  path: /assets/img/posts/open-source-ai-radar-dec-2026-edition-5.webp
  alt: "Open Source and AI Radar cover for December 2026 edition 5, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to edition 5 of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 26 December 2026.** This edition covers **20–26 December 2026**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 26 December 2026". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such. Benchmark figures quoted from READMEs and model cards are the creators' own claims unless stated otherwise.

[Edition 4](/posts/github-huggingface-weekly-radar-december-2026-edition-4/) was about teaching agents how to behave. This week that theme grew up and put on a suit: a catalogue of 3,967+ agent skills hit #1 on GitHub Trending, your coding agent can now direct a cinematic launch film, and NVIDIA's LLM vulnerability scanner is trending because production agents need red-teaming. On the model side, the spread is the story — a 560B multimodal flagship from inclusionAI at one end, and a 26.4B reasoning model compressed into 4.8 GB for a fanless laptop at the other.

---

## A. GitHub Trending Projects

The ten projects below come from this week's GitHub Trending chart. Projects already covered in [edition 4](/posts/github-huggingface-weekly-radar-december-2026-edition-4/) that trended again — claude-code-best-practice and Argus — are not repeated here, and long-established projects (immich, mlflow) were skipped in favour of genuinely emerging ones.

### 1. [google/GNM](https://github.com/google/GNM)

**By:** Google · **Language:** Python · **Stars:** 10,093 · **Forks:** 933 · **License:** Apache-2.0

**The problem it solves.** Building a believable digital human usually means licensing a parametric body model or stitching together research code that was never meant to ship.

**What it does.** GNM (Generative aNthropometric Model) is an open ecosystem of parametric human models. The release includes GNM Head — a high-fidelity statistical 3D head model with controllable skin, eyeballs, teeth and tongue — a preview of GNM Body (unified body/head/hands with decoupled skeletal and soft-tissue identity, expressions and articulated pose, released 21 December), and GNM Head Prediction, which converts ordinary RGB images and video into expressive 3D head meshes. Backends cover NumPy, JAX, PyTorch and TensorFlow, and the Apache-2.0 license explicitly allows commercial use.

**Use cases.** Digital humans and avatars, computer-vision and graphics research, generative-AI character pipelines, OpenXR avatar fitting from video.

**Getting started** (Python 3.12+):

```bash
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

**Why it is trending.** Two releases landed inside this coverage window, and a permissively licensed parametric human model from Google is exactly the kind of foundation asset 3D builders star immediately (my analysis).

### 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

**By:** Leonxlnx · **Language:** TypeScript · **Stars:** 13,503 · **Forks:** 840 · **License:** MIT · **Stars this week:** 9,306 (per the trending page)

**The problem it solves.** A polished product launch film normally needs a motion designer; most indie builders have a coding agent instead.

**What it does.** Cinetic is a motion-design skill for coding agents. You give the agent a brief — launch film, feature demo, explainer — and Cinetic Studio helps it write the script, animate artwork, cut to music and check the export. Crucially, you receive the film **and the editable code**. It includes launch direction, timed script rehearsal, eight compositing effects with runnable examples, and pace/export review, defaulting to 1920×1080 at 60 fps. It also ships as Codex and Claude Code plugins.

**Use cases.** Launch videos, feature demos and explainers made by solo builders without a motion designer.

**Getting started:**

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Local rendering uses Python 3.10+ and FFmpeg.

**Why it is trending.** It was the biggest weekly gainer on the chart. "Your coding agent can now direct a launch film" is a highly shareable demo, and editable code — not a locked render — is how developers want AI media to work (my analysis).

### 3. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

**By:** kalil0321 · **Language:** Python · **Stars:** 12,428 · **Forks:** 1,144 · **License:** MIT

**The problem it solves.** Many useful websites have no public API, so developers hand-glue clients from DevTools network tabs and copied cURL commands.

**What it does.** Give it a website and a goal ("fetch all Apple jobs"): a browser visits the site — driven by you or an AI agent — network traffic is captured to a HAR file, and your configured model writes a working typed API client in Python, JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C or PowerShell. Modes cover manual browsing, agent-driven browsing, and regenerating a client from a previous capture.

**Use cases.** Clients for sites with no public API, job/data aggregation, internal tooling against dashboards you are authorised to use.

**Getting started:**

```bash
uv tool install reverse-api-engineer
reverse-api-engineer
```

**A caution worth repeating:** captures hold the cookies and tokens of visited sites, as the README itself states. Only use it on sites you are authorised to access, and respect their terms.

**Why it is trending.** It automates a tedious, universal developer chore and plugs directly into the coding agents developers already use (my analysis).

### 4. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

**By:** DeepSeek-AI · **Language:** C++ · **Stars:** 12,860 · **Forks:** 1,347 · **License:** MIT

**The problem it solves.** AI training and inference at scale are storage problems as much as GPU problems: data loading, checkpointing and KV-cache all need a shared layer that keeps up.

**What it does.** 3FS (Fire-Flyer File System) is DeepSeek's distributed file system built on modern SSDs and RDMA networks, with a disaggregated architecture, strong consistency via CRAQ, stateless metadata services, and FUSE plus user-space I/O interfaces. The `vnext` branch adds erasure coding and a dedicated KVCache client. The README reports production figures from DeepSeek's own clusters — a 240-node cluster averaging 0.96 TiB/s read, and a 300-node KVCache instance storing roughly 100 PiB; those are the project's own numbers, not independent benchmarks.

**Use cases.** Large-scale training data loading, parallel checkpointing, KV-cache storage for LLM inference. Realistically for teams running serious GPU clusters, not laptops.

**Getting started.** This is a heavy build (the README suggests about 32 GiB RAM and 60 GiB disk for a full build with tests); start from the Docker build environment in the README.

**Why it is trending.** Production AI-infrastructure internals at this scale are rarely open-sourced, and infrastructure engineers notice (my analysis).

### 5. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

**By:** fastrepl · **Language:** Rust · **Stars:** 14,619 · **Forks:** 1,072 · **License:** MIT

**The problem it solves.** AI meeting notetakers usually send a bot into your call and your transcript to someone else's cloud.

**What it does.** Anarlog is an open-source, local-first alternative to Granola: it captures device audio without a bot joining, transcribes on-device where supported, and keeps notes and transcripts in a local SQLite database with Markdown export. Bring your own API key or a local OpenAI-compatible server; cloud features are optional. Version 2.0 rebuilt the shell natively in Rust/GPUI — the README reports cold launch dropping from 4,404.8 ms to 248.7 ms and idle memory from 985.1 MiB to 52.2 MiB on macOS, its own figures. A local CLI and MCP server let your agents search your meetings without a cloud account. Honest limits are stated too: no SOC 2/ISO/HIPAA claims, and Windows/Linux are beta.

**Use cases.** Private meeting notes for founders and consultants, and a local knowledge base your own agents can search.

**Getting started** (macOS 15+):

```bash
brew install --cask anarlog
```

**Why it is trending.** Bot-free, private meeting notes are a live pain point, and the GPUI rewrite story gives Rust developers a second reason to star it (my analysis). GPUI itself was in [edition 4](/posts/github-huggingface-weekly-radar-december-2026-edition-4/); its showcase apps keep arriving.

### 6. [NVIDIA/garak](https://github.com/NVIDIA/garak)

**By:** NVIDIA · **Language:** Python · **Stars:** 13,316 · **Forks:** 1,953 · **License:** Apache-2.0

**The problem it solves.** An LLM feature can fail in ways normal tests never catch — prompt injection, data leakage, jailbreaks, hallucinated misinformation.

**What it does.** garak (Generative AI Red-teaming & Assessment Kit) is, in its own words, to LLMs what nmap or Metasploit are to networks: a vulnerability scanner with more than 190 probes covering hallucination, leakage, prompt injection, toxicity and jailbreaks, tagged to OWASP LLM Top 10, AVID, CWE and EU AI Act taxonomies. It can target local models, hosted APIs, frameworks like LangChain, and plain REST/WebSocket endpoints.

**Use cases.** Pre-launch red-teaming of chatbots and agents, regression-testing guardrails, security audits of LLM features — only on systems you own or are authorised to test.

**Getting started:**

```bash
python -m pip install -U garak
garak --list_probes
python3 -m garak --target_type huggingface --target_name gpt2 --spec probes.dan.Dan_11_0
```

**Why it is trending.** As agents ship to production, "how do we test how this breaks?" becomes a standard question, and garak is the established scanner answer (my analysis).

### 7. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

**By:** HKUDS · **Language:** Python · **Stars:** 43,873 · **Forks:** 6,892 · **License:** MIT

**The problem it solves.** Quant research tooling is fragmented: data here, backtesting there, paper trading somewhere else, reports by hand.

**What it does.** Vibe-Trading is an agent-native trading research workspace: ask in chat and the agent researches companies and markets, builds and backtests strategies, runs paper/shadow accounts, and produces reports. It ships a CLI, a web UI, an API server and an MCP server, with broker connectors listed (including Zerodha) under per-profile permissions. The README shows near-daily updates through this coverage window, and there is a technical report on arXiv.

**Use cases.** Strategy backtesting and factor research, paper trading before risking capital, scheduled market-research briefings.

**Getting started** (Python 3.11–3.14):

```bash
pip install vibe-trading-ai
vibe-trading init
vibe-trading
```

**A caution worth repeating:** trading agents can lose real money and backtests are not guarantees — the README itself flags survivorship bias in one benchmark. Treat this as a research and paper-trading tool, not financial advice.

**Why it is trending.** "Vibe coding" energy applied to quant finance, with a release cadence that makes it feel like a product rather than a demo (my analysis).

### 8. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

**By:** sickn33 · **Language:** Python · **Stars:** 55,168 · **Forks:** 7,898 · **License:** MIT for original code (CC BY 4.0 for original writing; third-party terms apply to imported skills)

**The problem it solves.** Every coding agent now supports skills, but writing a good `SKILL.md` playbook for every task — PR review, database migrations, SEO — is its own job.

**What it does.** A library of 3,967+ installable agent skills for Claude Code, Codex, Cursor, Gemini CLI, Copilot and more, with local catalog discovery, agent-owned skill selection, stack validation and plan preview. There are specialised plugin packs (Web App Builder, Security Engineer, Marketing/SEO), bundles, a hosted catalog and a machine-readable manifest. The README notes it hit GitHub Trending daily #1 (global and Python) on 21 December, inside this window.

**Use cases.** Giving coding agents repeatable workflows without writing every skill yourself; teams standardising agent behaviour across tools.

**Getting started** (preview first, pinned to a release):

```sh
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.4.0
gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v23.4.0
```

**A caution worth repeating:** skills are instructions your agent will follow. Review before installing, especially imported third-party skills — the README's own preview/plan steps exist for this reason.

**Why it is trending.** Skills have become the plugin format of the agent era; one catalog that works across every major coding agent is an obvious bookmark (my analysis).

### 9. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

**By:** Thysrael · **Language:** Python · **Stars:** 19,153 · **Forks:** 2,676 · **License:** MIT

**The problem it solves.** Keeping up with tech and finance news means doom-scrolling five feeds and still missing the one story that mattered.

**What it does.** Horizon is a self-hosted AI news radar: you configure your own sources (RSS and more, including optional financial news), profiles score items 0–10 against a threshold, topics are deduplicated, and a daily briefing in English and Chinese is generated. It supports multiple AI providers, per-category quotas, delivery by email/webhook/WeChat/Feishu/GitHub Pages, an MCP server, and scheduled runs via GitHub Actions.

**Use cases.** A personal daily briefing from your own source list, team digests, replacing scrolling with a scored digest.

**Getting started:**

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
cp .env.example .env
cp data/config.example.json data/config.json
docker compose run --rm horizon
```

**Why it is trending.** "Build your own news radar" is a perfect weekend project with daily payoff — this very series approves (my analysis).

### 10. [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)

**By:** Jakubantalik · **Language:** HTML · **Stars:** 8,134 · **Forks:** 379 · **License:** custom terms (use in unlimited personal/commercial projects; only redistributing the library itself as a competing kit is restricted; tooling is MIT) · **Stars this week:** 1,047 (per the trending page)

**The problem it solves.** Polished UI micro-interactions usually mean adopting a motion library, or hand-tuning easings you will never get quite right.

**What it does.** An interactive collection of 66 crafted CSS transitions (51 free, 15 Pro), each with a live demo and a copy-ready, self-contained snippet with semantic custom properties, namespaced classes and a `prefers-reduced-motion` guard. It is also packaged as an installable agent skill, so Cursor, Claude Code or Codex can apply the transitions for you, plus a "Refine" tool that aligns your running app's transitions to the library's motion tokens as reversible overrides.

**Use cases.** Modals, dropdowns, success checks and error shakes without a motion library; consistent UI motion applied by your coding agent.

**Getting started:**

```bash
npx transitions-dev add card-resize
npx transitions-dev list
npx skills add Jakubantalik/transitions.dev
```

**Why it is trending.** Small, demo-first and immediately usable — the lowest-friction kind of repository to star (my analysis).

---

## B. Trending Hugging Face Models

The top of this week's chart is dominated by edition 4 models and their GGUF quantisations, so the picks below favour genuinely new arrivals and task variety: a multimodal flagship, a compressed edge reasoner, an agentic-coding MoE, on-device speech, and video generation.

### 1. [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash)

**By:** inclusionAI · **Task:** image-text-to-text (text, image and video in; tool calling) · **Parameters:** 560B total, 25B active per token (card-reported; safetensors total ≈564.5B in FP8) · **License:** MIT · **Likes:** 300 · **Downloads:** 1,283 · **Released:** 24 December 2026 (Hub repository created)

The biggest new arrival of the week. Ling-3.3-flash is a native multimodal mixture-of-experts model — 512 routed experts plus one shared, 8 activated per token — with a 1M-token context window and thinking on by default, toggleable per request. Card-reported scores include an Artificial Analysis Intelligence Index of 41 (up from 30 for Ling-3.2-flash) and a hallucination rate down from 34.7% to 20.8%; those are the creator's figures.

**Practical applications.** Long-context document understanding, scientific reasoning, multi-step workflow automation, image and video understanding.

**Hardware.** Documented serving is datacentre-class: SGLang/vLLM on 8× 141 GB-class GPUs (H200/B200) or 4× GB300/B300. This is not a local model.

**Try it:**

```bash
docker pull lmsysorg/sglang:ling-3.3-flash
python3 -m sglang.launch_server --model-path inclusionAI/Ling-3.3-flash --tp-size 8 --trust-remote-code --host 0.0.0.0 --port 30000
```

### 2. [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)

**By:** Fermion Research · **Task:** text generation (reasoning, tool use, local agents) · **Parameters:** 26.4B, compressed 10.87× to 4.80 GB (card-reported; custom weights format, so no safetensors total) · **License:** Fermion Community License 1.1 (free for research/education/personal use and smaller organisations with registration; larger organisations need a commercial licence) · **Likes:** 490 · **Downloads:** 8,989 · **Released:** 23 December 2026 (Hub repository created)

The compression story continues from edition 4's loyal-6gb. Neutrino-2 is a looped-architecture 26.4B model squeezed into under 5 GB, with a 131,072-token context and reasoning-effort control from none to max. The card claims it retains 98.8% of the official release's accuracy across 9 benchmarks, and documents 102.1 tokens/second sustained on a fanless 16 GB MacBook Air — creator-reported figures.

**Practical applications.** Private local agents, an offline coding and reasoning assistant, edge deployment.

**Hardware.** Documented: Apple silicon (macOS 26+) or an NVIDIA GPU with 6 GB+ VRAM; full 131K context fits in 6.3 GB RAM with its KV cache scheme, per the card.

**Try it:**

```bash
pip install -U fermion-research
fermion chat neutrino-2
fermion serve neutrino-2
```

### 3. [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)

**By:** NVIDIA · **Task:** text generation (reasoning, agentic coding, tool use) · **Parameters:** ~30B total, ~3B active (safetensors total ≈31.58B) · **License:** OpenMDW License Agreement v1.1 · **Likes:** 1,109 · **Downloads:** 20,602 · **Released:** 18 December 2026 (Hub repository created; still trending at #6 this week)

A hybrid Mamba/MoE/attention model post-trained with Cascade RL and on-policy distillation across nearly a million agentic environments — SWE tasks, terminal work, front-end, cybersecurity, even 3D creation. Card benchmarks include SWE Verified 75.7 and Terminal-Bench 2.1 at 85.3, and it is documented to work with mini-swe-agent, Claude Code, OpenCode and OpenHands. Context limit is 1,048,576 tokens.

**Practical applications.** Autonomous software engineering, terminal agents, cybersecurity tasks, tool-using agents.

**Hardware.** Test hardware documented as 1–8× H100/H200 or GB200; the vLLM recipe runs on a single GPU in BF16. No consumer-GPU requirement is published.

**Try it:**

```bash
vllm serve nvidia/Nemotron-Labs-Cascade-3-30B-A3B --served-model-name nemotron-cascade-3 --tensor-parallel-size 1 --dtype bfloat16 --max-model-len 1048576 --trust-remote-code --enable-auto-tool-choice --tool-call-parser qwen3_coder
```

### 4. [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1)

**By:** Neuphonic · **Task:** text-to-speech (streaming, voice cloning, word timings) · **Parameters:** ~37M speech model + ~10.7M audio decoder (card-reported) · **License:** NeuTTS Open License 1.1 (voice encoder Apache-2.0) · **Likes:** 304 · **Downloads:** 7,353 · **Access:** gated — accept the terms first

The small-model counterpoint to everything above: an 80 MB download that does multilingual text-to-speech entirely on CPU, in 9 languages: English, French, German, Spanish, Portuguese, Italian, Korean, Chinese and Japanese. It has 22 built-in voices, clones a voice from 5–8 seconds of audio, normalises numbers/dates/prices from plain text, and emits per-word timings. The card claims #1 on the Open TTS Leaderboard as of 22 December and a 47 ms median time-to-first-speech across 43 Android phones; creator-reported figures.

**Practical applications.** Offline voice assistants, accessibility read-aloud, captions with word highlighting, on-device narration.

**Hardware.** CPU only — no GPU or PyTorch. Python SDKs for macOS (Apple silicon), Linux and Windows, plus Swift, Android and C SDKs; even a Raspberry Pi 5 qualifies per the card.

**Try it** (after accepting the licence and logging in):

```bash
pip install neutts
```

```python
from neutts import NeuTTSMini
import soundfile as sf

tts = NeuTTSMini()
wav = tts.infer("It costs $5 on 3 May.", speaker="amelia")
sf.write("speech.wav", wav, tts.sample_rate)
```

### 5. [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3)

**By:** DataifyResearch · **Task:** image-to-video / reference-to-video with audio · **Parameters:** not disclosed (no safetensors total in the API and no count on the card) · **License:** MiniMax H3 Community License Agreement (per the card; territorial and use restrictions apply) · **Likes:** 426 · **Downloads:** 666,356

A fine-tune/merge on MiniMax-H3 aimed at the hard parts of AI video: dynamic motion and combat choreography, complex camera movement, and multi-reference generation — trained on 1–9 reference images plus 1–3 reference audio clips, multi-shot up to 21 shots, with dialogue, soundscape and music in the output. The author's own 6-pair comparison against the baseline reports better motion and audio sync but weaker reference consistency and temporal stability — an unusually honest card.

**Practical applications.** Cinematic short-form video, character-consistent multi-shot scenes, dialogue scenes with a voice reference.

**Hardware.** Not published on the card; no VRAM or GPU requirement is stated.

**Try it:** there is no code snippet on the card. Usage is via a ComfyUI workflow supporting MiniMax-H3 `ref2va`, connecting prompt, reference images and reference audio using the structured prompt format shown on the card.

---

## C. Trending Hugging Face Datasets

### 1. [aimar00/OpenFrontier-10K](https://huggingface.co/datasets/aimar00/OpenFrontier-10K)

**By:** aimar00 · **License:** MIT for the curation and synthetic splits (upstream prompts keep their original licenses — check the per-row `source` column) · **Likes:** 552 · **Downloads:** 3,040 · **Access:** open

**What it is.** The week's clear breakout dataset, created 23 December and trending at #1 by a wide margin. It is an open, verified, multi-teacher reasoning dataset for post-training small open-weights models: frontier-hard tasks paired with programmatically verified solutions (SymPy equivalence, Python unit tests, CUDA/Triton kernel verification, exact MCQ extraction). The main split has 10,051 rows, 97.4% with full reasoning traces, across domains from AI/ML research and terminal/code to GPU kernels and cyber. Everything is decontaminated against held-out December 2026 benchmarks.

**Size and format.** About 231 MB of Parquet across four configs: `default` (10,051 rows), `preferences_clean` (642 DPO pairs), `preferences` (1,064 rows) and `rollouts` (2,084 GRPO/RLVR rows with three-valued rewards).

**Use cases.** Training only, per the card: SFT/distillation, then DPO on the clean preference pairs, then RLVR/GRPO on the rollouts — then evaluate cleanly on the decontaminated benchmarks.

**Access:**

```python
from datasets import load_dataset

ds = load_dataset("aimar00/OpenFrontier-10K", split="train")
dpo = load_dataset("aimar00/OpenFrontier-10K", "preferences_clean", split="train")
rl = load_dataset("aimar00/OpenFrontier-10K", "rollouts", split="train")
```

### 2. [uchicagobooth/SWE-Decision](https://huggingface.co/datasets/uchicagobooth/SWE-Decision)

**By:** uchicagobooth · **License:** Apache-2.0 · **Likes:** 121 · **Downloads:** 4,138 · **Access:** open

**What it is.** Decision data with probabilities attached. Most datasets record which answer was right; this one records how likely each option was, as a probability distribution per row. Two tasks: Programming — given an implementation and a natural-language test, will it pass? — and Routing — given a question, candidate LLMs and their past performance, which model should a router pick? The card calls it the largest decision-model dataset at 17M+ examples; that superlative is the creator's claim. Splits are grouped so the same question never leaks across train/validation/test.

**Size and format.** 17,264,163 examples, about 14.96 GiB of compressed Parquet across train/validation/test splits.

**Use cases.** Training calibrated decision models: predicting test-pass outcomes so coding agents stop wasting tokens, and cost-efficient LLM routing. The validation/test splits support calibration evaluation against the probability targets.

**Access** (stream it — it is ~15 GiB):

```python
from datasets import load_dataset

train_stream = load_dataset("uchicagobooth/SWE-Decision", split="train", streaming=True)
```

### 3. [cyberplayground-bench/cyberplayground](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)

**By:** cyberplayground-bench · **License:** mixed (code Apache-2.0, data CC BY 4.0, third-party snapshots keep upstream licences) · **Likes:** 285 · **Downloads:** 18,135 · **Access:** open

**What it is.** A benchmark for repository-level agentic vulnerability discovery: 501 synthesized vulnerabilities — none of them known CVEs — planted across 90 real open-source projects, spanning 70 CWE types, 9 languages and 16 application domains. The agent audits blind: it is not told whether, how many, what type, or where. Card-reported findings include agents reading only 3.7% of a large repository yet stopping voluntarily, and three repeated runs verifying 42–47% more vulnerabilities than one.

**Size and format.** 178 tasks (102 memory-suite, 76 web-suite); task archives are 3.73 GB to download, ground-truth answers another 1.77 GB, with a JSONL task index.

**Use cases.** Evaluation only — the card carries a canary GUID and an explicit "never appear in training corpora" notice. Benchmark security and code-audit agents; keep the answers outside the agent's sandbox.

**Access:**

```bash
git clone https://github.com/cyberplayground-bench/cyberplayground
cd cyberplayground
python3 scripts/fetch_data.py --task json-c-t01
```

---

## D. Weekly Highlights

**Most interesting GitHub project: [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic).** 9,306 stars in one week for a skill that turns your coding agent into a motion designer — and returns editable code, not just a render. If edition 4's Ponytail showed agents learning restraint, Cinetic shows them learning taste. Honourable mention: agentic-awesome-skills, because 3,967 skills in one catalog is what the skills era looks like at scale.

**Most useful AI model: [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2).** A 26.4B reasoning model in 4.8 GB that runs on a fanless laptop is the kind of number that changes who gets private, offline AI. Ling-3.3-flash is the week's flagship, but Neutrino-2 is the one most readers could actually run tonight. Read its community licence before commercial use.

**Most interesting dataset: [aimar00/OpenFrontier-10K](https://huggingface.co/datasets/aimar00/OpenFrontier-10K).** Verified reasoning traces, clean DPO pairs and GRPO rollouts in one 231 MB package, decontaminated against the benchmarks you would evaluate on. That is post-training data done properly.

**The trends to take away (my analysis):**

1. **Skills are becoming infrastructure.** A 3,967-skill catalog at #1, a motion-design skill as the week's biggest gainer, transitions packaged as a skill — edition 4's "skills are the new documentation" is now "skills are the new app store", which makes reviewing what you install (see garak, also trending) part of the job.
2. **The model spread keeps widening.** 560B multimodal flagships and 80 MB CPU speech models trended in the same week. Capability per gigabyte, not headline size, is still the honest metric.
3. **Agents are being measured like employees.** A blind vulnerability-discovery benchmark, decision data with calibrated probabilities, verified post-training rollouts — the field is building the performance reviews its agents will be judged by.

**What to explore next week.** Install one skill from agentic-awesome-skills (preview it first) or let Cinetic cut a launch film for your side project. If you ship an LLM feature, run garak against it before your users do. And if you train small models, OpenFrontier-10K's three-stage recipe is a ready-made weekend experiment. For the previous week's picks, see [edition 4](/posts/github-huggingface-weekly-radar-december-2026-edition-4/), and for where the local-inference wave started, [edition 3](/posts/github-huggingface-weekly-radar-december-2026-edition-3/).

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 6 arrives next Saturday.*
