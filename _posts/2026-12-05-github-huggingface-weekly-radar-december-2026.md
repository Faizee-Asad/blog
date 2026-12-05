---
title: "GitHub & Hugging Face Weekly Radar – December 2026"
date: 2026-12-05 21:00:00 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 2: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 29 November–5 December 2026 — agent fleets, team harnesses, Qwen4 and Amazon Ergo."
image:
  path: /assets/img/posts/open-source-ai-radar-dec-2026.webp
  alt: "Open Source and AI Radar cover for December 2026, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to edition 2 of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 5 December 2026.** This edition covers **29 November–5 December 2026**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 5 December 2026". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such.

Last week the story was agents growing up. This week the story is agents **teaming up** — and getting a formal education. Of the ten GitHub projects below, four are about running agents together (a fleet, a team harness, a plugin system, a skills framework), two teach agents to design and diagram, and one is Anthropic publishing machine-checked mathematics. On the model side, the week belonged to the giants: Qwen's new flagship multimodal model and Amazon's first frontier open-weights release, both landing within days of each other.

---

## A. GitHub Trending Projects

The ten projects below follow the order GitHub Trending showed them this week. Two projects that also trended — mvanhorn/last30days-skill and google-labs-code/stitch-skills — are not repeated here because they were covered in [edition 1](/posts/github-huggingface-weekly-radar-november-2026/).

### 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

**By:** Anthropic · **Language:** Lean · **Stars:** 1,991 · **Forks:** 258

**The problem it solves.** Frontier AI research is full of results that are hard to verify — a claimed proof or a claimed algorithm bound is only as good as the checking behind it. Machine-checked formalisation turns "trust me" into "the compiler checked it".

**What it does.** Formal-math is Anthropic's collection of machine-checked Lean 4 formalisations. Each subdirectory is a self-contained Lake project with its own toolchain pin, README and build instructions. The first entries are serious mathematics: a formalisation that more than two thirds of the zeros of the Riemann zeta function are simple and on the critical line, and formalisations of recent 3SUM and all-pairs shortest-paths algorithm bounds. Projects follow the Palomar submission template, so they plug straight into that registry.

**Use cases.** Verifying mathematical claims with a proof checker, studying how frontier results are formalised in Lean 4, and benchmarking AI systems on real research-level mathematics.

**Getting started.** Pick a project subdirectory, build it from inside that directory following its own README — each project pins its own Lean and Mathlib versions.

**Why it is trending.** The smallest star count in this section, and the top of the trending page anyway (my analysis). An AI lab publishing its own formal mathematics, openly, is a statement about where research verification is heading — and about what AI labs think their models should be able to do next.

### 2. [p-e-w/heretic](https://github.com/p-e-w/heretic)

**By:** p-e-w · **Language:** Python · **Stars:** 45,634 · **Forks:** 8,697 · **License:** AGPL-3.0

**The problem it solves.** Open-weight models ship with behaviours their users may not want — heavy-handed refusals, sycophancy, filler-heavy "slop" — and fixing that normally means expensive fine-tuning or living with it.

**What it does.** Heretic is training-free language model modification: it edits a model's behaviour directly, without retraining. It can remove censorship, suppress slop, reduce sycophancy, and more, working on the weights you already have.

**Use cases.** Customising an open-weight model for your own product's tone and policies, research into model behaviour editing, and self-hosted assistants that answer the way you want them to.

**Getting started.** Follow the README to point Heretic at a local model and apply the modification you want.

**Why it is trending.** It is the week's most argued-about idea (my analysis): the ability to reshape a model's behaviour without training is powerful, useful, and — for safety-minded readers — worth thinking hard about before using.

### 3. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**By:** VoltAgent · **Language:** — (a collection of Markdown files) · **Stars:** 134,323 · **Forks:** 14,731 · **License:** MIT

**The problem it solves.** Coding agents generate UI from your prompt, but without a design system to aim at, the results are inconsistent — every screen looks like it came from a different product.

**What it does.** Awesome-design-md is a curated collection of DESIGN.md files analysing popular brand design systems. Drop one into your project and your coding agent generates a UI that matches that brand's look — typography, spacing, colour, component style.

**Use cases.** Giving an agent a concrete design target for a new product, prototyping a UI in a specific brand style, and studying how real design systems are specified.

**Getting started.** Copy a DESIGN.md file from the collection into your project and reference it when you ask your agent to build UI.

**Why it is trending.** At 134K stars it is the second most-starred project on this week's chart. It is also the cheapest idea on the list: a Markdown file as the whole design system, and the agent does the rest.

### 4. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

**By:** zhouxiaoka · **Language:** Python · **Stars:** 22,288 · **Forks:** 3,100 · **License:** MIT

**The problem it solves.** Turning a long podcast, interview or course into short clips for TikTok, Reels and Shorts is manual, slow work — or it means paying a subscription to a cloud clipping service.

**What it does.** AutoClip is the open-source, local-first alternative to OpusClip: feed it a long video and it automatically cuts short clips, generates subtitles, covers and publishing copy, tuned for Douyin, Xiaohongshu, TikTok, Reels and YouTube Shorts. It also ships as an MCP server, so agents can drive it.

**Use cases.** Podcast and course creators repurposing long content, social teams producing Shorts at volume, and agents that clip video as part of a publishing workflow.

**Getting started.** Install it locally following the README, point it at a video link or file, and it produces the clips, subtitles and copy.

**Why it is trending.** Local-first, zero subscription, and it speaks the language of the creator economy: one link in, publish-ready clips out.

### 5. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

**By:** cathrynlavery · **Language:** HTML · **Stars:** 79,453 · **Forks:** 5,569 · **License:** MIT

**The problem it solves.** Ask an agent to draw a diagram and you usually get Mermaid slop — generic boxes, default colours, a diagram that looks like every other diagram. Editorial-quality diagrams need taste, and taste is hard to prompt.

**What it does.** Diagram-design is an editorial diagram design system for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder and Pi: 54 diagram types as self-contained HTML and SVG, with a strict style — no shadows, no Mermaid defaults. Your agent produces diagrams that look designed, not generated.

**Use cases.** Architecture diagrams in documentation, presentation-ready visuals from an agent, and any project where diagrams are part of the product's face.

**Getting started.** Add the design files to your agent's setup as described in the README, then ask your agent to draw a diagram.

**Why it is trending.** It names a real annoyance precisely — "No Mermaid slop" — and it is the second design-for-agents project in this week's top ten, which says the design layer of the agent stack is being built right now.

### 6. [stablyai/orca](https://github.com/stablyai/orca)

**By:** Stability AI · **Language:** TypeScript · **Stars:** 157,839 · **Forks:** 10,167 · **License:** MIT

**The problem it solves.** Coding agents are powerful, but each one lives in its own subscription and its own window. Running a team of them — Claude Code, Grok, Agy, Codex — means juggling apps, tabs and bills.

**What it does.** Orca lets you run a fleet of bots with your own subscriptions, on desktop, mobile and a remote runtime. One place to manage several agents, each working on its own task.

**Use cases.** Running multiple coding agents in parallel on a large project, managing agents from your phone, and teams that want one control plane for several agent subscriptions.

**Getting started.** Install Orca on desktop or mobile, connect your existing agent subscriptions, and launch bots from one interface.

**Why it is trending.** The most-starred project on this week's chart, and the clearest sign of the week's theme: agents are no longer a single assistant in a terminal — they are a fleet you manage.

### 7. [obra/superpowers](https://github.com/obra/superpowers)

**By:** obra · **Language:** Shell · **Stars:** 333,155 · **Forks:** 29,869 · **License:** MIT

**The problem it solves.** Coding agents are capable but undisciplined: they skip tests, forget the plan, and improvise process. Raw capability without a methodology produces impressive-looking messes.

**What it does.** Superpowers is an agentic skills framework and software development methodology that works: a set of skills that teach your agent how to develop software properly — planning, testing, reviewing — instead of just generating code fast.

**Use cases.** Any team that wants its agents to follow a real development process, solo developers who want their agent to behave like a disciplined colleague, and a starting point for building your own skill library.

**Getting started.** Install the skills into your agent following the README, then work through a normal task and watch the process change.

**Why it is trending.** At 333K stars it dwarfs everything else on the chart — and it was already in the demo carousel for this blog's Instagram series earlier this week. The market has decided: the winning unit of agent software is not the model, it is the skill.

### 8. [yc-software/qm](https://github.com/yc-software/qm)

**By:** Y Combinator (yc-software) · **Language:** TypeScript · **Stars:** 16,334 · **Forks:** 2,025 · **License:** MIT

**The problem it solves.** Most agents are designed like personal assistants. Making one work for a whole team quickly gets complex: shared context, permissions, secrets, and everyone stepping on each other's work.

**What it does.** QM is a multiplayer agent harness for teams, in Slack and on the web. Everyone gets their own isolated workspace, and you run it in your own cloud, with your own models and keys.

**Use cases.** Teams that want a shared agent in Slack, organisations that need agents to run on their own infrastructure, and multi-user agent workflows where isolation matters.

**Getting started.** Deploy it for your organisation following the README (Node 24.15+), connect your model keys, and invite the team in Slack.

**Why it is trending.** The third fleet/team project in this week's top ten, and this one comes from Y Combinator. "Multiplayer agents" is the idea of the month — and self-hosting with your own keys is the part that makes it credible for real teams.

### 9. [cursor/plugins](https://github.com/cursor/plugins)

**By:** Cursor · **Language:** TypeScript · **Stars:** 21,827 · **Forks:** 2,706 · **License:** not listed in the GitHub API data at research time

**The problem it solves.** Every coding tool invents its own extension format, so a capability built for one agent does not travel to another. Plugin authors rebuild the same thing for each platform.

**What it does.** This repository holds the Cursor plugin specification and the official Cursor plugins. It is the canonical definition of how plugins for Cursor work — the standard other tools can build against.

**Use cases.** Building a plugin for Cursor, studying how a major coding agent defines extensibility, and tracking which official plugins Cursor ships.

**Getting started.** Read the specification in the repository, then build against it or install one of the official plugins.

**Why it is trending.** When the most popular AI editor publishes its plugin spec openly, every tool in the ecosystem pays attention — specifications are where lock-in dies.

### 10. [thesysdev/openui](https://github.com/thesysdev/openui)

**By:** Thesys · **Language:** TypeScript · **Stars:** 17,881 · **Forks:** 1,280 · **License:** MIT

**The problem it solves.** Generative UI — interfaces created on the fly by an AI — has no shared standard. Every demo is a one-off, and nothing interoperates.

**What it does.** OpenUI is the open standard for generative UI: a specification for how AI-generated interfaces are described and rendered, so a generated interface can work across tools instead of being trapped in one demo.

**Use cases.** Building products where the UI is generated per user or per task, research into generative interfaces, and standardising how agents hand interfaces back to people.

**Getting started.** Read the standard in the repository and build a renderer or generator against it.

**Why it is trending.** Two open standards for the agent-to-human interface trended in two weeks — AG-UI in edition 1, OpenUI now. The race to define how agents show us their work is genuinely on.

---

## B. Trending Hugging Face Models

### 1. [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

**By:** Qwen (Alibaba) · **Task:** image-text-to-text (multimodal) · **Parameters:** ~56.8B total (Mixture-of-Experts, 3B active) · **License:** Apache-2.0 · **Likes:** 4,916 · **Downloads:** 63,617 · **Released:** 3 December 2026

The week's flagship. Qwen4-35B-A3B is a multimodal MoE model — image and text in, text out — released on 3 December, two days before this edition's research date. The ecosystem moved instantly: Unsloth's GGUF build alone passed 7.4 million downloads, and community variants filled the trending list all week. A new Qwen generation landing this fast, with this much community tooling on day one, is the clearest signal in this section that Qwen is now the default open-weights family for serious work.

**Practical applications.** Document and screenshot understanding, visual question answering, multimodal support assistants, and a self-hosted vision-language model at a size real teams can run.

**Hardware.** The Hub card does not publish a VRAM figure; as a planning rule for a ~57B MoE with 3B active parameters, expect a high-memory GPU in full precision, or use a quantised GGUF build for smaller hardware.

**Try it:**

```python
from transformers import pipeline

pipe = pipeline("image-text-to-text", model="Qwen/Qwen4-35B-A3B")
result = pipe("chart.png", text="Summarise the trend shown in this chart.")
print(result)
```

### 2. [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)

**By:** Amazon (FMR) · **Task:** text generation · **Parameters:** ~1.1T total (Mixture-of-Experts) · **License:** custom Amazon Ergo open-weight license — read it before commercial use · **Likes:** 2,320 · **Downloads:** 20,274 · **Released:** 23 November 2026

Amazon's first frontier open-weights model, and it arrives at a scale nobody else in this section touches: roughly 1.1 trillion total parameters as an MoE, offered in MXFP4, MXFP8 and BF16 variants. The model card describes it as built for software engineering and agentic workflows — designed to tackle complex, long-running tasks. Amazon also ships it on Bedrock, so the same weights are available hosted or self-hosted.

**Practical applications.** Long-running coding agent tasks, complex multi-step agentic workflows, and teams that want frontier-scale open weights on their own infrastructure.

**Hardware.** The Hub card does not publish a VRAM figure; a trillion-parameter MoE in MXFP4 is the realistic route for self-hosting, and even that needs serious GPU memory — check the model card's deployment notes before planning hardware. If that scale sounds familiar, this blog's guide to running [Kimi K3, a 2.78T open-weight model, locally](/posts/kimi-k3-gguf-how-to-run-the-worlds-largest-open-weight-ai-model-locally/) covers the same kind of planning.

**Try it:** load it through the transformers-based tooling documented on the model card, or try it hosted on Amazon Bedrock.

### 3. [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)

**By:** Baidu · **Task:** image-text-to-text · **Parameters:** ~3.3B · **License:** MIT · **Likes:** 1,884 · **Downloads:** 24,016 · **Released:** 25 November 2026

The most unusual model of the week. Unlimited-SVG is a 3.3B vision-language model whose output is SVG — scalable vector graphics, the format behind logos, icons and illustrations. Instead of generating a raster image you cannot edit, it generates vector artwork you can open, tweak and scale to any size. It is small, MIT-licensed, and ships with code on GitHub as well as the Hub.

**Practical applications.** Generating logos and icons, editable illustrations for products and docs, and design assets that stay crisp at any size.

**Hardware.** At ~3.3B parameters it is the lightest model in this section — a single consumer GPU, or even CPU inference for small jobs, is a realistic starting point.

**Try it:** follow the usage examples in the model's GitHub repository (linked from the model card).

### 4. [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)

**By:** Google · **Task:** image-text-to-text (medical, multimodal) · **Parameters:** ~25.8B total (Mixture-of-Experts, 4B active) · **License:** listed as "other" on the Hub, and the model card is gated — check the card's terms and request access before use · **Likes:** 317 · **Downloads:** 3,509 · **Released:** 1 December 2026

**Parameters and downloads:** the parameter count above comes from the Hub API's safetensors data; the card itself was not readable without access at research time, so treat the capability details below as the model family's documented purpose, not as claims from this specific card.

MedGemma 2 is Google's open medical model family, and this 26B instruction-tuned variant is its multimodal flagship: a model built to understand medical images and text together. The download count is still small because the release is days old and gated — but a medical multimodal model from Google, openly released, is exactly the kind of thing researchers and health-tech builders watch for.

**Practical applications.** Medical image understanding, clinical documentation support, and health-tech research — always with a clinician in the loop, never as a diagnostic tool on its own.

**Hardware.** The Hub card does not publish a VRAM figure; as a planning rule for a ~26B MoE with 4B active parameters, expect a high-memory GPU, or a quantised build for smaller hardware.

**How to use it.** Request access on the model card, then load it through the transformers-based tooling documented there.

### 5. [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)

**By:** Mistral AI · **Task:** feature extraction (embeddings) · **Parameters:** ~1.24B · **License:** Apache-2.0 · **Likes:** 517 · **Downloads:** 6,779 · **Released:** 18 November 2026

The quietest release of the week, and possibly the most useful. Mistral Multimodal Embed — codename "Clipstral" — is a 1.24B dual encoder that maps images, videos and multilingual text into one shared 1,024-dimensional embedding space. Matching text and visuals lie close together, so the same embeddings serve text-to-image and text-to-video search (and the reverse), visual search with an image or video as the query, zero-shot classification and deduplication. There is a paper behind it (arXiv:2611.40240) and a blog post on Mistral's site.

**Practical applications.** Multimodal search over photo and video libraries, retrieval for RAG systems that include images, and deduping large media collections.

**Hardware.** At ~1.24B parameters it runs comfortably on a single consumer GPU, and CPU inference is feasible for small batches.

**Try it:**

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("mistralai/Mistral-Multimodal-Embed-1B")
emb = model.encode(["a photo of a crowded market", "diagram of a neural network"])
print(emb.shape)
```

---

## C. Trending Hugging Face Datasets

### 1. [google/physical-engineerings-last-exam](https://huggingface.co/datasets/google/physical-engineerings-last-exam)

**By:** Google · **License:** CC-BY-4.0 · **Likes:** 352 · **Downloads:** 784,922

**What it is.** Physical-Engineering's Last Exam (dev set): a benchmark of hard physics and engineering problems, in question-answering form. The name is a deliberate echo of the "last exam" benchmarks that try to measure what models still cannot do — this one targets the physical sciences and engineering specifically.

**Size and format.** Fewer than 1,000 examples (the Hub's size category is "n<1K"); a single `task_cards.parquet` dev split, with a JSONL version alongside it.

**What type of data.** Text question-answer task cards in physics and engineering.

**Use cases.** Evaluating a model's physics and engineering reasoning, stress-testing multimodal models on technical problems, and tracking how fast frontier models close the gap on hard science.

**Access.** Load it directly with the datasets library:

```python
from datasets import load_dataset

ds = load_dataset("google/physical-engineerings-last-exam")
print(ds)
```

### 2. [harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)

**By:** harness-hub · **License:** listed as "other" on the Hub — check the dataset card before use · **Likes:** 179 · **Downloads:** 11,042 · **Released:** 27 November 2026

**What it is.** UltraTerminal is a terminal-agent dataset: task data for training and evaluating agents that work in a terminal. It ships in four splits — coding, cyber, knowledge work, and hard — which reads like a deliberate map of what terminal agents are actually asked to do.

**Size and format.** 1,000–10,000 examples (the Hub's size category); JSONL files, one per split.

**What type of data.** Terminal task trajectories and prompts across coding, security, knowledge work and hard cases.

**Use cases.** Training terminal agents, evaluating how well an agent handles real command-line work, and building benchmarks for the agent harnesses in section A.

**Access.**

```python
from datasets import load_dataset

ds = load_dataset("harness-hub/UltraTerminal", split="coding")
print(ds[0])
```

### 3. [nvidia/PhysicalAI-Autonomous-Vehicles](https://huggingface.co/datasets/nvidia/PhysicalAI-Autonomous-Vehicles)

**By:** NVIDIA · **License:** listed as "other" on the Hub (a LICENSE.pdf ships with the dataset) — check its terms before use · **Likes:** 1,229 · **Downloads:** 296,834

**What it is.** A physical-AI dataset for autonomous vehicles: sensor and calibration data for self-driving research, published as part of NVIDIA's physical-AI programme. The file layout is parquet chunks of camera calibration data — this is raw, real-world driving data, not a toy benchmark.

**Size and format.** The Hub API does not disclose a clean size figure at research time; check the dataset card for the current file layout. The dataset is gated — you request access on the card before downloading.

**What type of data.** Autonomous-vehicle sensor and camera-calibration data.

**Use cases.** Training and evaluating perception models for self-driving, simulation-to-real transfer research, and building digital twins of driving environments. It pairs naturally with last week's pick, NVIDIA's simready-assets — simulation assets on one side, real vehicle data on the other.

**Access.** Request access on the dataset card, then download under the terms in its LICENSE.pdf.

---

## D. Weekly Highlights

**Most interesting GitHub project: [anthropics/formal-math](https://github.com/anthropics/formal-math).** A trillion-parameter model is news; an AI lab publishing machine-checked proofs of new mathematics is a shift. If models are going to do research, someone has to define what "checked" means — Anthropic just published part of the answer.

**Most useful AI model: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B).** A new flagship generation, Apache-2.0, multimodal, with 7.4 million downloads of its GGUF build in two days. When the community moves that fast, the model is not just good — it is the new default.

**Most interesting dataset: [google/physical-engineerings-last-exam](https://huggingface.co/datasets/google/physical-engineerings-last-exam).** 784,922 downloads for a benchmark with fewer than 1,000 questions. That ratio tells you how hungry the field is for a hard, honest test of scientific reasoning.

**The trends to take away (my analysis):**

1. **Agents are becoming a team sport.** Orca runs a fleet, QM is a multiplayer harness, Cursor standardises plugins, and Superpowers supplies the methodology. Last week's theme was agents growing up; this week they started organising. If you run one agent today, plan for running several.
2. **The open-weights frontier just got crowded.** Qwen4 and Amazon Ergo landed within ten days of each other, from two of the biggest names in the field. The gap between "open weights" and "frontier" is closing fast — and both releases are multimodal or agent-shaped, not plain chat models.
3. **Design is now part of the agent stack.** Two of the ten trending projects are about making agents produce good design and diagrams. The agent toolchain is filling in from the bottom up: first the models, then the skills, now the taste.

**What to explore next week.** If you run agents for a living, give Superpowers an honest hour — it is the most-starred project of the week for a reason. If you have a spare GPU evening, the Qwen4 GGUF build is the fastest way to feel what the new generation can do; for running it fully offline, this blog's guide to [Atomic Chat, the offline AI chatbot for local models](/posts/atomic-chat-offline-ai-chatbot-local-llm/) is the natural companion. And if you design anything, drop a DESIGN.md into your next project and watch what your agent does with it. For the previous week's picks, see [edition 1](/posts/github-huggingface-weekly-radar-november-2026/).

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 3 arrives next Saturday.*
