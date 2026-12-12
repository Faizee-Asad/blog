---
title: "GitHub & Hugging Face Weekly Radar – December 2026 (Edition 3)"
date: 2026-12-12 21:00:00 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 3: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 6–12 December 2026 — local inference, governed agents, Ideogram 4.6 and a brain foundation model."
image:
  path: /assets/img/posts/open-source-ai-radar-dec-2026-edition-3.webp
  alt: "Open Source and AI Radar cover for December 2026 edition 3, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to edition 3 of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 12 December 2026.** This edition covers **6–12 December 2026**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 12 December 2026". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such.

Last week the story was agents teaming up. This week it is **big models on ordinary hardware** — and agents getting permission slips. Three of the ten GitHub projects below are inference engines trying to squeeze frontier-sized models onto the Mac or PC you already own, a fourth trains and runs them from one desktop app, and the rest of the chart is about control: who an agent may act for, which secrets it may touch, and how much of your context window it is allowed to waste. On Hugging Face, Qwen4 quantisations still fill the top of the trending list after last week's launch, so this edition's model picks are the new arrivals underneath them: an image editor, a speech recogniser, a 3B agent model, a song generator, and a foundation model for brain recordings.

---

## A. GitHub Trending Projects

The ten projects below follow the order GitHub Trending showed them this week. Three projects that also trended — thesysdev/openui, stablyai/orca and VoltAgent/awesome-design-md — are not repeated here because they were covered in [edition 2](/posts/github-huggingface-weekly-radar-december-2026/).

### 1. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

**By:** magnitudedev · **Language:** Rust · **Stars:** 18,152 · **Forks:** 1,540 · **License:** Apache-2.0

**The problem it solves.** The best open models are now Mixture-of-Experts giants: tens of billions of parameters, of which only a small fraction activate for each token. A normal inference engine still wants the whole model in fast memory, so the model you can run is decided by your GPU, not by what you need.

**What it does.** Magnitude is an open-source inference engine that spreads a model across your GPU, RAM and SSD. VRAM holds the shared layers and the most-used experts, system RAM holds the next tier, and the rest streams from disk — the README's argument is that since only around 5% of experts activate per token, tiering is a good trade. It works on Apple Silicon, NVIDIA, AMD and Intel GPUs, or on CPU alone, on macOS, Linux and Windows, and one click connects it to agents such as Pi, OpenCode, Hermes and Codex. It runs GGUF models from Hugging Face in supported families.

**Use cases.** Running a large MoE model on a laptop or desktop that could never hold it in VRAM, private local agents on everyday hardware, and experimenting with frontier open weights without renting a GPU.

**Getting started.** Download the installer for your platform from the README, pick a supported GGUF model, and connect your agent.

**Why it is trending.** It topped the weekly chart (my analysis) because it attacks the exact bottleneck of the Qwen4 era: the models got big faster than people's hardware did. For a companion read on running models fully offline, see this blog's guide to [Atomic Chat, the offline AI chatbot for local models](/posts/atomic-chat-offline-ai-chatbot-local-llm/).

### 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

**By:** BitterSecurity · **Language:** Python · **Stars:** 11,217 · **Forks:** 2,005 · **License:** Apache-2.0

**The problem it solves.** Most "AI hacker" demos run a scanner and print a report. Real red-team work is a chain — reconnaissance, exploitation, privilege escalation, lateral movement, command and control — and each step changes what the next step should be.

**What it does.** Decepticon is an autonomous red-team agent built around that chain: 16 specialist agents organised by kill-chain phase (orchestration, reconnaissance, exploitation, post-exploitation, vulnerability research, and domain specialists for Active Directory, cloud, smart contracts and reversing), each with a fresh context window per objective. It ships as an interactive CLI, can be driven from Claude Code or Codex, and installs as a Python library (`pip install decepticon`). The project reports a 102/104 (98.08%) pass rate on the XBOW validation benchmarks — that is the project's own reported figure, linked from its README.

**Use cases.** Authorised penetration testing and red-team exercises, security research, and benchmarking how far autonomous agents get against realistic targets.

**Getting started.** Follow the README's install commands, which start the services with Docker Compose, or install the SDK with pip. Only ever run it against systems you own or are explicitly authorised to test — the README says the same, in stronger words.

**Why it is trending.** Security agents have been promised for two years; a structured, multi-agent implementation with a public benchmark is what the field was waiting to argue about (my analysis).

### 3. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

**By:** langbot-app · **Language:** Python · **Stars:** 23,695 · **Forks:** 2,335 · **License:** Apache-2.0

**The problem it solves.** Your customers and community already live in chat apps — WhatsApp, Telegram, Discord, Slack, WeChat, QQ, Lark. An AI assistant that requires a new app or a new website starts with an adoption problem.

**What it does.** LangBot puts AI agents inside those chat apps: workflow, agent and knowledge-base orchestration plus a plugin system, managed from one dashboard. You can choose a model directly, connect an existing Dify, Coze or n8n app, or load your own documents into a knowledge base. It can answer customer questions, look after a community group, and take routine work off a team.

**Use cases.** Support and community bots where your users already are, internal team assistants in Slack or Lark, and small businesses that want an AI front desk on WhatsApp or Telegram without building the plumbing.

**Getting started.** One line self-hosts it:

```bash
curl -fsSL https://langbot.app/install.sh | bash
```

or clone the repo and use Docker Compose. A hosted cloud version is also offered.

**Why it is trending.** Chat is where the users are, and LangBot is one of the most complete open-source bridges between chat platforms and modern agent tooling (my analysis).

### 4. [Niko1221/Strata](https://github.com/Niko1221/Strata)

**By:** Niko1221 · **Language:** C++ · **Stars:** 61,256 · **Forks:** 7,002 · **License:** MIT

**The problem it solves.** Even when a big model technically fits your hardware, getting it running — the right quantisation, the right engine build for your GPU, the right settings — is where most people give up.

**What it does.** Strata is a one-click inference engine for Windows, Linux and Mac supporting Intel, AMD, NVIDIA and Apple hardware, with no account needed. Its model packs are sized to hardware: for Qwen4-35B-A3B it offers Compact (11.49 GB, made for a 12 GiB graphics card), Balanced (22.64 GB, 24 GiB card) and Ultra (28.08 GB, 32 GiB card), and the README says every pack starts on a 6 GiB graphics card or a Mac with 16 GiB of memory. It works as a desktop app or with your favourite coding tools.

**Use cases.** Chatting, coding and image work with large local models, and giving non-expert users a local AI that installs like a normal app.

**Getting started.** Download the installer from the releases page, choose a model pack that matches your hardware, and start chatting — on first start the app downloads the engine build for your graphics card.

**Why it is trending.** At 61K stars it is the second most-starred project in this section, and its hardware-sized model packs are exactly the packaging local AI has been missing (my analysis).

### 5. [andrewyng/openworker](https://github.com/andrewyng/openworker)

**By:** Andrew Ng · **Language:** Python · **Stars:** 23,308 · **Forks:** 3,412 · **License:** MIT

**The problem it solves.** Agent demos can do anything; agent products must ask first. The missing piece for everyday work is governance: which tools may the agent touch, and which actions need a human's approval?

**What it does.** OpenWorker is a desktop app for everyday work — research, writing, code review, tasks across the tools you already use — plus an agent harness SDK for building your own agentic desktop and web apps. You bring your own cloud model key or run locally with Ollama, set permissions for your agents, and decide which actions need approval; commands can run inside an NVIDIA OpenShell sandbox. The desktop app is in open beta for macOS (Apple Silicon) and Windows.

**Use cases.** A governed AI coworker for documents, folders and pull requests, and a harness for developers building agentic apps with approval controls built in rather than bolted on.

**Getting started.** Download the desktop app, add a model key (or point it at Ollama), and ask for something real. Developers should start from the harness SDK README in the repo.

**Why it is trending.** When Andrew Ng ships an agent product, the field reads the design decisions — and the headline decision here is permissions first (my analysis).

### 6. [Infisical/infisical](https://github.com/Infisical/infisical)

**By:** Infisical · **Language:** TypeScript · **Stars:** 33,847 · **Forks:** 2,876 · **License:** MIT, except the `ee` directories (premium enterprise features)

**The problem it solves.** Secrets — API keys, certificates, credentials — end up scattered across `.env` files, chat messages and CI settings. Now AI agents need access to those same systems, and handing an agent a real credential is an invitation to leak it through a prompt injection.

**What it does.** Infisical is an open-source security infrastructure platform: secrets management with versioning and rotation, secret scanning, certificate management, a key management system, and privileged access management. The newest piece is Agent Vault, which gives AI agents access to APIs such as LLM providers, GitHub and Slack without ever handing them a real credential — requests go through a proxy that attaches the credential at the network boundary.

**Use cases.** Centralising secrets for a team, preventing credential leaks, and giving agents useful API access with a blast radius you control.

**Getting started.** Self-host with Docker:

```bash
git clone https://github.com/Infisical/infisical
cd infisical && cp .env.example .env
docker compose -f docker-compose.prod.yml up -d
```

Then create an account at `http://localhost:80`, or use Infisical Cloud instead.

**Why it is trending.** Agent Vault is the right idea at the right moment (my analysis): every team wiring agents into real systems hits the credential problem within a week.

### 7. [mksglu/context-mode](https://github.com/mksglu/context-mode)

**By:** mksglu · **Language:** JavaScript · **Stars:** 37,579 · **Forks:** 2,522 · **License:** Elastic License 2.0 (ELv2)

**The problem it solves.** A coding agent reads files, runs commands and fetches pages — and every byte of output lands in its context window. A single noisy install log can cost thousands of tokens and push the useful context out.

**What it does.** Context Mode is a free, local plugin for 11 coding agents (including Claude Code, Codex, Pi, OpenCode, Gemini CLI and Copilot CLI). It runs tool work in a local sandbox, keeps the full output in a SQLite FTS5 index on your machine, and gives the agent only the part it asks for. The project's own benchmarks report reductions such as 37,761 bytes of npm install output becoming 435 bytes in context (98.8% fewer) — the repo description summarises this as "99% fewer bytes in context". Zero telemetry; usage data stays on your machine.

**Use cases.** Longer, cheaper coding-agent sessions, large repositories where tool output drowns the conversation, and anyone paying per token for agent work.

**Getting started.** Install the plugin for your agent following the README's per-agent instructions, then work normally and watch what reaches the context window.

**Why it is trending.** It names a cost every agent user has felt but few had measured (my analysis) — and it fixes it locally, for free.

### 8. [jundot/omlx](https://github.com/jundot/omlx)

**By:** jundot · **Language:** Python · **Stars:** 25,556 · **Forks:** 2,579 · **License:** Apache-2.0

**The problem it solves.** Running LLMs on a Mac usually forces a choice between convenience and control: pin your everyday models in memory, swap heavier ones in on demand, set context limits — and do it without babysitting a terminal.

**What it does.** oMLX is an LLM inference server for Apple Silicon with continuous batching and tiered KV caching, managed from the macOS menu bar. The KV cache persists across a hot in-memory tier and a cold SSD tier, so past context stays cached and reusable across requests even when the conversation changes — the README argues this is what makes local LLMs practical for real coding work with tools like Claude Code. It supports text LLMs, vision-language models, OCR models, embeddings and rerankers, with a web admin dashboard.

**Use cases.** A personal model server on a Mac, local coding agents with long reusable context, and running several models with menu-bar management.

**Getting started.**

```bash
brew install jundot/omlx/omlx
omlx start
```

or download the macOS app (`.dmg`) from the releases page.

**Why it is trending.** Apple Silicon machines are the most common "serious" local-AI hardware in the world, and oMLX is built exactly for how their owners work (my analysis).

### 9. [unslothai/unsloth](https://github.com/unslothai/unsloth)

**By:** Unsloth AI · **Language:** Python · **Stars:** 83,590 · **Forks:** 7,986 · **License:** Apache-2.0

**The problem it solves.** Running a model locally and training a model locally used to be two different toolchains, both fiddly. Fine-tuning in particular meant notebooks, version conflicts and VRAM arithmetic.

**What it does.** Unsloth now ships as a desktop app (Windows, Linux, macOS) plus a web Studio UI to run and train LLMs and diffusion models, supporting GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4 and FLUX, across NVIDIA, AMD and Intel GPUs, CPUs and the Vulkan backend. It supports LoRA, QLoRA, full fine-tuning, pretraining, RL and GRPO, and the project claims training up to 2x faster with 70% less VRAM and no accuracy loss. Its Qwen4 GGUF build was the most-downloaded model file on Hugging Face this week (see section B's introduction).

**Use cases.** Fine-tuning an open model on your own data, running quantised models locally, and exporting a trained model for deployment — from one app.

**Getting started.** Download the desktop app, or install from a terminal:

```bash
curl -fsSL https://unsloth.ai/install.sh | sh
```

**Why it is trending.** At 83K stars it is the most-starred project in this section, and it rode the Qwen4 wave better than anyone: when a flagship model lands, Unsloth's build is the one people actually download (my analysis).

### 10. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

**By:** ArnasDon · **Language:** TypeScript · **Stars:** 4,478 · **Forks:** 7,897 · **License:** MIT

**The problem it solves.** For millions of small businesses, WhatsApp is the shop counter — but a proper CRM for it (shared inbox, pipelines, broadcasts) usually means a monthly SaaS subscription per seat.

**What it does.** wacrm is a free, self-hosted CRM template for WhatsApp on the official WhatsApp Business API: a shared inbox where multiple agents work one number with per-conversation assignment, status and notes; contacts with tags, custom fields, CSV import and deduplication; Kanban sales pipelines with deals linked to conversations; broadcasts with Meta-approved templates; and no-code automations. The stack is Next.js 16, React 19, TypeScript and Tailwind v4, with Supabase (Postgres, Auth, Storage) underneath.

**Use cases.** Clinics, shops, agencies and any small team running sales or support on WhatsApp that would rather fork and brand their own CRM than rent one.

**Getting started.** Fork the repo, customise it, and deploy it — the README walks through hosting options, and is explicit that the expected flow is fork → customise → deploy, not upstream contribution.

**Why it is trending.** The smallest star count here and the most forks — 7,897 forks against 4,478 stars (my analysis). People are not just admiring this one; they are taking it home.

---

## B. Trending Hugging Face Models

A note on what is *not* here: the top of the Hugging Face trending list this week is still Qwen4-35B-A3B and its quantisations (Unsloth's GGUF build alone reached 26,277,564 downloads by research time). Qwen4 was edition 2's flagship pick, so the five models below are the strongest new arrivals underneath it.

### 1. [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)

**By:** Ideogram · **Task:** image-to-image / text-to-image (editing and generation) · **Parameters:** ~9.3B · **License:** Ideogram 4.6 Non-Commercial (weights gated; commercial use allowed for companies under US$1M annual revenue, per the model card) · **Likes:** 883 · **Downloads:** 5,285 · **Released:** 1 December 2026

Ideogram 4.6 dev is an open-weight image model built for precise editing: start with an image, describe one change — recolour an object, swap a material, restyle a product, revise the lettering — and it changes what you asked for and keeps the rest, so each result becomes the source for the next edit. It accepts one or more reference images (combine a subject, a product and a style from several images), and without a reference it generates from text, with strong in-image text rendering. Architecturally it is a flow-matching, single-stream Diffusion Transformer using Qwen3-VL-8B-Instruct as its text encoder, sampling in 12 steps without classifier-free guidance, at up to 4K resolution. The card reports it ranks first on Rapidata's Multi-step Image Edit leaderboard as of 9 December 2026.

**Practical applications.** Product photography variants and colourways, campaign and social creatives, character-consistent illustration, and cleaning up real photos one instruction at a time.

**Hardware.** Full-precision weights download at 38 GB including the text encoder, VAE and prompt LoRA; the fp8 (21 GB) and nf4 (14 GB) builds fit the whole model on a single 24 GB GPU, per the model card.

**Try it** (after accepting the gate on the model page and logging in with `hf auth login`):

```python
import torch
from diffusers import Ideogram46Pipeline

pipe = Ideogram46Pipeline.from_pretrained(
    "ideogram-ai/Ideogram-4.6-dev", dtype=torch.bfloat16
)
pipe.to("cuda")

image = pipe(
    "a ginger cat wearing a tiny wizard hat reading a spellbook",
    height=1024, width=1024,
    generator=torch.Generator("cuda").manual_seed(0),
).images[0]
image.save("ideogram4_6.png")
```

### 2. [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

**By:** Cohere Labs · **Task:** automatic speech recognition · **Parameters:** ~2.15B · **License:** Apache-2.0 · **Likes:** 898 · **Downloads:** 23,495 · **Released:** 4 December 2026

Cohere Transcribe 2 is an open-weight speech recognition model for 14 languages (Arabic, German, Greek, English, Spanish, French, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Vietnamese and Chinese — note Hindi is not in the list). It adds word-level timestamps, detects the spoken language, produces either verbatim or clean transcripts, and doubles as a forced aligner. The architecture is a Conformer-based encoder-decoder, and a 450M-parameter Nano sibling offers the same features for smaller hardware. It is supported natively in Transformers from v5.27.0.

**Practical applications.** Meeting and podcast transcription with timestamps, subtitle generation, call-centre analytics, and aligning existing transcripts to audio.

**Hardware.** At ~2.15B parameters it is a comfortable single-GPU model, and the Nano variant targets much smaller setups; the card does not publish a specific VRAM figure.

**Try it:**

```bash
pip install "transformers[torch,audio]>=5.27.0"
```

then load `CohereLabs/cohere-transcribe-2.0` with Transformers following the model card's quick start.

### 3. [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)

**By:** Nanbeige · **Task:** text generation (agentic) · **Parameters:** 3B non-embedding (~4.17B total in the safetensors files) · **License:** Apache-2.0 · **Likes:** 1,183 · **Downloads:** 8,899 · **Released:** 8 December 2026

The most interesting small model of the week. Nanbeige4.3-3B is a compact agentic model with a Looped Transformer architecture, aimed at coding, tool use, office work, deep research and reasoning. Its training recipe is the story: On-Policy Distillation from its 33B sibling between SFT and RL, focusing on the turns where the teacher excels and the student struggles. The card claims it outperforms all ≤4B baselines and leads larger 9B–15B models overall, with a fast Non-Thinking mode for local workflows — those are the project's reported results, so read the technical report before betting a product on them. Languages are English and Chinese, and the repo uses custom code.

**Practical applications.** A local agent brain for laptops and edge devices, tool-calling assistants, and research into how far distillation can push a 3B model.

**Hardware.** A 3B-class model is realistic on a consumer GPU or a modern laptop; the card does not publish a specific VRAM figure.

**Try it:** load it with Transformers, SGLang or vLLM following the card's quickstart (note the `custom_code` tag — review the code before running it, as with any custom-code model).

### 4. [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)

**By:** ACE Music · **Task:** text-to-audio (music and song generation) · **Parameters:** not disclosed in the Hub API data at research time · **License:** ACE Music v1 Flash Community License (code is Apache-2.0) · **Likes:** 363 · **Downloads:** 1,251 · **Released:** 11 December 2026

The newest model in this edition, released the day before research. ACE Music V1 Flash generates a whole song from one prompt — up to 10 minutes of 48 kHz stereo, sung in 30 languages (the language list includes Hindi) or instrumental, from a description and optional lyrics. It is built on Qwen3.5-2B-Base modified into a looped transformer, and it streams: the card reports first audio after 4.4 seconds on an RTX 5090 and a 3-minute-40-second song finished in 55 seconds. It can also write melody and chords in ABC notation for you to edit, and cover a song you give it.

**Practical applications.** Background music and jingles for videos, demo songs for songwriters, game and app soundtracks, and multilingual song experiments.

**Hardware.** The card says it runs on Apple Silicon, NVIDIA, AMD, Vulkan or CPU, down to an 8 GB laptop GPU, with the installer picking the configuration for your GPU.

**Try it:** download the app from the code repository's releases (macOS, Windows, Linux), or try it in the browser at acemusic.ai before installing anything.

### 5. [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)

**By:** Meta (facebook) · **Task:** brain-signal foundation model (EEG, MEG, iEEG, fMRI, fNIRS) · **Parameters:** ~130M · **License:** CC-BY-NC-4.0 · **Likes:** 322 · **Downloads:** 27,627 · **Released:** 2 December 2026

The strangest and most fascinating release of the week. Universal Brain Model is a foundation model jointly trained on five kinds of human brain recording — EEG, MEG, intracranial EEG, fMRI and fNIRS — pretrained on 113k hours of public recordings as a masked autoencoder: 75% of the brain tokens are masked, and the model predicts them together with features of the presented stimuli. This base checkpoint holds the encoder; the card notes it was trained on a subset of the pretraining studies, with updated checkpoints and a large model coming. The intended use is research on brain decoding and brain foundation models — explicitly not clinical diagnosis or decisions about individuals.

**Practical applications.** Extracting features from research brain recordings, fine-tuning for decoding tasks, and comparing approaches on the NeuralBench benchmark.

**Hardware.** At ~130M parameters the encoder itself is small; the practical requirement is the Python 3.12+ neuroai stack (NeuralSet, NeuralTrain, NeuralFetch, NeuralBench) rather than GPU size. The card does not publish a VRAM figure.

**Try it:**

```bash
pip install git+https://github.com/facebookresearch/universal-brain
```

then follow the card's embedding tutorial for your recording type.

---

## C. Trending Hugging Face Datasets

### 1. [AmphionLive/EmiliaDuplex](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex)

**By:** AmphionLive · **License:** Apache-2.0 · **Likes:** 236 · **Downloads:** 59,868 · **Released:** 7 December 2026 · **Access:** gated — accept the conditions on the dataset page first

**What it is.** Full-duplex speech sessions for spoken question answering, direct tool use and delegation — training data for voice systems that can listen while they speak, handle interruptions and backchannels, and delegate work to a backend agent mid-conversation. Each row is an entire call as one 16 kHz stereo FLAC: left channel the user, right channel the assistant, sharing a sample clock so pauses, overlaps and interruptions are preserved.

**Size and format.** 2,869,488 rows across the default, filtered-out and validation configurations (the Hub size category is 1M–10M), stored as Parquet shards with timing metadata and embedded two-channel audio. The three task splits are `delegation`, `tool_use` and `qa`.

**What type of data.** Stereo call audio with transcripts, turn timings, interruption/yield labels, and tool-call and delegation events on an aligned model timeline.

**Use cases.** Training and evaluating full-duplex voice assistants, interruption handling, and spoken front-ends that delegate to coding or research agents.

**Access.** Request access on the dataset page, sign in with `hf auth login`, then stream a split:

```python
from datasets import load_dataset

ds = load_dataset("AmphionLive/EmiliaDuplex", "default", split="qa", streaming=True)
print(next(iter(ds)))
```

### 2. [LumineResearch/Lumine2-data](https://huggingface.co/datasets/LumineResearch/Lumine2-data)

**By:** LumineResearch · **License:** CC-BY-4.0 for LumineResearch's materials (the gameplay shows commercial games whose content belongs to their developers and publishers — read the card's license section) · **Likes:** 480 · **Downloads:** 49,548 · **Released:** 30 November 2026

**What it is.** The gameplay dataset released with Lumine 2, an open generalist agent for completing full-length AAA games: 8,788 hours of human gameplay across 134 commercial PC games in 13 genres — clean 1080p/60 Hz video (with Chinese in-game HUD and UI) paired with synchronised Windows keyboard and mouse event logs, recorded by experienced, consenting, paid players, often across full main storylines.

**Size and format.** 7,689 recordings (mean 68.6 minutes) in 3,023 uncompressed TAR shards totalling 41.02 TB, in WebDataset style. There are no predefined splits — and at 41 TB, nobody downloads this casually.

**What type of data.** Gameplay video plus keyboard/mouse event logs, with macro-event JSONL files per recording.

**Use cases.** Research on generalist agents, visual control, imitation learning and world models, plus game testing and detecting automated play. The card explicitly asks that it not be used for cheating or automation that breaks a game's terms of service.

**Access.** Start with a single shard:

```python
import json, tarfile
from huggingface_hub import hf_hub_download

path = hf_hub_download(
    repo_id="LumineResearch/Lumine2-data",
    repo_type="dataset",
    filename="genshin/shards/part-00000.tar",
)
with tarfile.open(path, mode="r|*") as tar:
    for m in tar:
        if m.isfile() and m.name.endswith(".jsonl"):
            events = [json.loads(l) for l in tar.extractfile(m) if l.strip()]
            print(m.name, len(events))
```

### 3. [RSI-Exam/RSI-Exam-1.0](https://huggingface.co/datasets/RSI-Exam/RSI-Exam-1.0)

**By:** RSI-Exam · **License:** MIT · **Likes:** 148 · **Downloads:** 1,979 · **Released:** 7 December 2026

**What it is.** A benchmark for recursive self-improvement through executable research. Each task hands an agent a working method and lets it run its own experiments for up to 12 hours with a self-check on visible inputs; a separate verifier then executes the submitted method once on hidden inputs the agent never sees, so the score measures whether the improvement generalises. The full benchmark holds 80 tasks across six domains (AI models and systems, robotics and perception, optimisation and search, and more), contributed by more than 130 domain experts from 50 institutions; this repository releases 35 public tasks with their full grading containers, keeping 45 private.

**Size and format.** Fewer than 1,000 examples by Hub size category — this is a task bank, not a training corpus: task environments, Dockerfiles, data-source notes and grading containers.

**What type of data.** Executable research tasks with starter methods, visible inputs, and hidden-input verifiers.

**Use cases.** Evaluating whether an agent system can genuinely improve its own methods, comparing model–harness combinations (the card's leaderboard covers 19 systems), and designing harder agent evaluations.

**Access.** Setup and harness configuration live in the linked GitHub repository (aiming-lab/RSI-Exam); the paper is arXiv:2612.12838 and the leaderboard is at rsi-exam.ai.

---

## D. Weekly Highlights

**Most interesting GitHub project: [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude).** Strata and oMLX are excellent, but Magnitude's tiered GPU/RAM/SSD design is the idea that changes what "local" means: the model no longer has to fit your graphics card, it has to fit your computer. If that holds up in daily use, the hardware bar for frontier open weights drops for everyone.

**Most useful AI model: [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0).** Apache-2.0, 2B parameters, word-level timestamps, language detection, verbatim or clean output, and a 450M Nano sibling. Transcription is unglamorous infrastructure that every product needs — with the one caveat that Hindi speakers must look elsewhere for now.

**Most interesting dataset: [RSI-Exam/RSI-Exam-1.0](https://huggingface.co/datasets/RSI-Exam/RSI-Exam-1.0).** Most benchmarks ask whether a model knows things. This one asks whether an agent can improve its own method and have the improvement survive contact with hidden inputs. That is the right question for 2027, asked early and in executable form.

**The trends to take away (my analysis):**

1. **Local inference is the week's main event.** Magnitude, Strata, oMLX and Unsloth all trended together, all riding the Qwen4 wave. The frontier model is now a download; the competition has moved to who runs it best on the hardware people already own.
2. **Agents are getting governed.** OpenWorker's approval permissions, Infisical's Agent Vault, and Context Mode's context discipline are three faces of one shift: from "can the agent do it?" to "may the agent do it, with which credentials, at what cost?"
3. **Small and specialised is winning its niches.** A 3B agent model distilled from a 33B teacher, a 2B transcriber, a 130M brain encoder — this week's model list has no giant in it, and it is stronger for that.

**What to explore next week.** If you have a Mac or a modest GPU, try running a Qwen4-class model through Strata or Magnitude and feel how far local inference has come. If you build with agents, give Context Mode an hour and measure your token bill before and after. And if you run a business on WhatsApp, fork wacrm before you renew that CRM subscription. For the previous week's picks, see [edition 2](/posts/github-huggingface-weekly-radar-december-2026/).

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 4 arrives next Saturday.*
