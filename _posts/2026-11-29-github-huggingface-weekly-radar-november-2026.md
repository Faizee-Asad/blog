---
title: "GitHub & Hugging Face Weekly Radar – November 2026"
date: 2026-11-29 04:19:30 +0530
categories: [AI, Open Source]
tags: [GitHub, Hugging Face, Open Source, AI Models, Weekly Radar]
description: "Open Source & AI Radar, edition 1: 10 trending GitHub projects, 5 Hugging Face models and 3 datasets from 22–28 November 2026 — agent skills, on-device models and simulation data."
image:
  path: /assets/img/posts/open-source-ai-radar-nov-2026.webp
  alt: "Open Source and AI Radar cover for November 2026, showing a radar sweep over trending GitHub repositories and Hugging Face AI models"
---

Welcome to the first edition of **Open Source & AI Radar**, a weekly scan of what is actually moving in open source and AI — not press releases, but the projects developers starred, the models they downloaded, and the datasets they started training on.

> **Research date: 29 November 2026.** This edition covers **22–28 November 2026**. Data was collected from GitHub Trending (weekly view), the GitHub API and the Hugging Face Hub API on the research date. Star, fork, like and download counts change daily, so treat every number below as "true on 29 November 2026". Facts are verified against the official sources linked in each entry; opinions and trend analysis are my own and are labelled as such.

One theme dominated this week, and it was not a new model architecture. It was **agents growing up**: of the ten GitHub projects below, six are skills, protocols or tools whose entire job is to make coding agents better at real work. On the model side, the pattern is the opposite of the last two years — smaller, multimodal, and built to run on your own hardware.

---

## A. GitHub Trending Projects

### 1. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

**By:** Alibaba · **Language:** Go · **Stars:** 57,068 · **Forks:** 4,718

**The problem it solves.** LLM code review tools are usually either dumb linters or a chatbot pasted onto a diff — noisy, shallow, and easy to ignore. Teams at scale need review comments that are precise enough to act on.

**What it does.** Open Code Review uses a hybrid design: deterministic pipelines handle the checks that rules can decide, and an LLM agent handles the judgement calls. It produces precise, line-level comments and ships a built-in multi-language ruleset covering classic production bugs — null-pointer risks, thread-safety issues, XSS and SQL injection. It works with OpenAI- and Anthropic-compatible model endpoints, and Alibaba describes it as battle-tested at their internal scale.

**Use cases.** PR review in large monorepos, a first-pass security review before human review, and consistent review standards across teams.

**Getting started.** Clone the repository, configure your model provider as described in the README, and run it against a pull request or local changes.

**Why it is trending.** Enterprise-grade tooling from a company that reviews code at Alibaba's scale, released openly — and it lands exactly when every team is asking how to make AI review trustworthy instead of noisy.

### 2. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

**By:** mvanhorn · **Language:** Python · **Stars:** 76,820 · **Forks:** 6,866

**The problem it solves.** Ask an AI about anything recent and you get either stale training data or a thin web search. What people actually said about a topic in the last month lives scattered across Reddit, X, YouTube, Hacker News and prediction markets.

**What it does.** Last30days is an agent skill that researches a topic across Reddit, X, YouTube, Hacker News, Polymarket and the open web, then synthesises a grounded summary of the last 30 days. Instead of one source's view, you get the shape of the current conversation, with recency built in.

**Use cases.** Pre-meeting briefings, product and competitor research, checking community sentiment before a launch, and catching up on any fast-moving topic.

**Getting started.** Add the skill to your coding agent following the README, then simply ask it to research a topic.

**Why it is trending.** At 76.8K stars it is the most-starred project on this week's chart — a sign that "skills" have become the unit of software people share, and that grounded, multi-source research is something everyone wants from their agent.

### 3. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

**By:** Chrome DevTools team (Google) · **Language:** TypeScript · **Stars:** 59,713 · **Forks:** 4,851

**The problem it solves.** Coding agents can write front-end code but historically could not *see* the result — no console errors, no network tab, no performance traces. They were debugging blind.

**What it does.** This is the official MCP server that gives coding agents access to Chrome DevTools: your agent can drive a real Chrome browser, inspect the page, read console output and network requests, and use DevTools' performance tooling while it works.

**Use cases.** Letting an agent reproduce and fix front-end bugs end-to-end, automated performance checks during development, and verifying UI changes in a real browser instead of guessing from code.

**Getting started.** Add the MCP server to your agent's MCP configuration as shown in the README, then ask your agent to inspect or debug a page.

**Why it is trending.** When the browser vendor itself ships the bridge between agents and DevTools, "agent can see the browser" stops being a hack and becomes the default workflow.

### 4. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)

**By:** Obsidian (official) · **Language:** Shell · **Stars:** 54,594 · **Forks:** 3,883

**The problem it solves.** Millions of people keep their knowledge in Obsidian vaults, but agents dropped into a vault often fumble the details — Obsidian-flavoured Markdown, Bases and JSON Canvas are open formats with their own rules.

**What it does.** The official skills from the Obsidian team teach your agent to work properly with Obsidian and its open formats, including Markdown, Bases and JSON Canvas. Your notes stop being a folder your agent tolerates and become a workspace it actually understands.

**Use cases.** Agents that organise and summarise your vault, generate Bases views from your notes, and create or edit canvas files without breaking their structure.

**Getting started.** Install the skills into your agent's skills directory as described in the README and point the agent at a vault.

**Why it is trending.** First-party skills from the app maker itself. When the vendor teaches the agent, the integration quality jumps — expect every serious notes/PKM tool to ship the same thing soon.

### 5. [meta/astryx](https://github.com/meta/astryx)

**By:** Meta · **Language:** TypeScript · **Stars:** 33,685 · **Forks:** 2,628

**The problem it solves.** Every product team rebuilds the same buttons, forms and layouts, and now faces a second problem: AI agents generating UI code produce inconsistent results when there is no design system to aim at.

**What it does.** Astryx is Meta's open-source design system — a fully customisable component foundation that is explicitly built to be "agent ready", so both humans and coding agents produce consistent interfaces from the same source of truth.

**Use cases.** Starting a new product UI on a proven system, re-skinning it to your brand through its theming, and giving your coding agent a component vocabulary it can use reliably.

**Getting started.** Follow the setup in the repository to add Astryx to your project, then build screens from its components and customise the theme.

**Why it is trending.** A design system from Meta is news on its own; one designed for the agent era — where half the "developers" reading it are LLMs — is the part worth watching.

### 6. [dream-num/univer](https://github.com/dream-num/univer)

**By:** DreamNum · **Language:** TypeScript · **Stars:** 32,070 · **Forks:** 2,864

**The problem it solves.** Embedding a real spreadsheet or document editor in your product usually means iframes to a third-party office suite, or months of building your own.

**What it does.** Univer is an open-source Office SDK: spreadsheets, documents and slides with editing, calculation, collaboration and file processing that you embed directly into your own product. Its current push is "AI office" — the same editing surface works for people and for AI agents acting on documents.

**Use cases.** SaaS products that need in-app spreadsheets, collaborative document editing without sending users elsewhere, and agents that create or modify office files inside your app.

**Getting started.** Add the Univer packages to your web application following the repository's documentation and mount the editor components.

**Why it is trending.** Univer has been around since 2022, but this week's chart shows it finding a second life: as agents start doing document work, an embeddable, agent-friendly office core becomes strategic infrastructure.

### 7. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

**By:** AG-UI Protocol (CopilotKit team) · **Language:** TypeScript · **Stars:** 22,063 · **Forks:** 2,192

**The problem it solves.** Agents can reason and call tools, but front-ends had no standard way to stream agent state, tool calls and intermediate results into a UI. Every team hand-rolled its own event format.

**What it does.** AG-UI is an open protocol — the Agent-User Interaction Protocol — that defines how agents and front-end applications communicate: streaming responses, tool-call lifecycles, shared state and human-in-the-loop interactions, in a framework-agnostic way.

**Use cases.** Building chat and copilot interfaces that show the agent working in real time, synchronising agent state with your UI, and swapping agent backends without rewriting the front-end.

**Getting started.** Implement the protocol on your agent backend and use the AG-UI client in your front-end, following the examples in the repository.

**Why it is trending.** Protocols are where ecosystems form. MCP standardised agent-to-tool; AG-UI is the leading attempt to standardise agent-to-interface, and the star growth says front-end developers feel the pain it removes.

### 8. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

**By:** backnotprop · **Language:** TypeScript · **Stars:** 15,548 · **Forks:** 1,478

**The problem it solves.** Agents write plans and code faster than humans can review them. The bottleneck moved from writing code to *steering* the agent — and steering through chat messages is clumsy.

**What it does.** Plannotator is a workspace for staying in the loop with your agents: shape and decide on plans, annotate them, review the resulting code, share it with your team, and send all the feedback back to the agent in one click instead of scattered chat comments.

**Use cases.** Reviewing an agent's implementation plan before it writes code, team review of agent-generated changes, and structured feedback loops for long-running agent tasks.

**Getting started.** Run Plannotator following the README, connect your coding agent, and review its next plan in the workspace instead of the terminal.

**Why it is trending.** It names the new bottleneck honestly. As agents get faster, the tools that help humans *direct* them become as important as the agents themselves.

### 9. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

**By:** Google Labs · **Language:** TypeScript · **Stars:** 13,885 · **Forks:** 1,697

**The problem it solves.** Google's Stitch turns prompts into UI designs, but getting an agent to use it well — and to carry the design into real code — needs more than an API key.

**What it does.** A library of Agent Skills built for the Stitch MCP server. Each skill follows the open Agent Skills standard, which makes the same skills compatible with Antigravity, Gemini CLI, Claude Code, Cursor and other coding agents.

**Use cases.** Generating UI with Stitch from inside your normal agent workflow, and reusing one skill library across several different coding agents.

**Getting started.** Set up the Stitch MCP server, install the skills as described in the README, and invoke them from your coding agent of choice.

**Why it is trending.** Two signals in one repo: Google Labs shipping for the skills ecosystem, and the Agent Skills standard working *across rival agents* — interoperability is winning over lock-in.

### 10. [n8n-io/nod](https://github.com/n8n-io/nod)

**By:** n8n · **Language:** TypeScript · **Stars:** 4,833 · **Forks:** 721

**The problem it solves.** Personal AI assistants usually live in someone else's cloud, act without asking, and only work with one vendor's model. The useful-but-boring admin of life — invoices, call prep, cancelling trials — stays manual.

**What it does.** Nod is an open-source personal agent that comes with its own computer. It chases invoices, prepares your calls and cancels trials on real websites — and it asks before it acts. It runs on your machine, with the model you choose. It is built by n8n, the workflow-automation company, which is exactly the background you would want for an agent that touches real accounts.

**Use cases.** Freelancers and small teams automating admin chores, an agent that browses and fills real websites under supervision, and a self-hosted assistant without vendor lock-in.

**Getting started.** Install it on your own machine following the README, connect the model you want to use, and give it a small supervised task first.

**Why it is trending.** The smallest star count in this section — deliberately included anyway (my analysis). "Agent with its own computer, that asks before acting, running locally" is the most concrete version yet of the personal-agent idea, and it comes from a company that ships automation for a living.

---

## B. Trending Hugging Face Models

### 1. [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)

**By:** Qwen (Alibaba) · **Task:** image-text-to-text (multimodal) · **Parameters:** ~27.8B · **License:** Apache-2.0 · **Likes:** 21,993 · **Downloads:** 5,595,700

The week's heavyweight. Qwen3.8-27B is a multimodal model — it takes image and text in, and produces text — in a 27B size class that serious teams can actually self-host, under a permissive Apache-2.0 license. Its download count (5.6 million on the Hub at research date) is an order of magnitude above everything else in this section, which tells you where production interest is going: one model that sees and reasons, at a size that fits real infrastructure.

**Practical applications.** Document and screenshot understanding, visual question answering, multimodal support assistants, and a self-hosted alternative to API-only vision models.

**Hardware.** The Hub card does not publish a VRAM figure; as a planning rule for a 27B model, expect a high-memory GPU in full precision, or use a quantised build to run it on smaller hardware.

**Try it:**

```python
from transformers import pipeline

pipe = pipeline("image-text-to-text", model="Qwen/Qwen3.8-27B")
result = pipe("receipt.png", text="Extract the total amount and date from this receipt.")
print(result)
```

### 2. [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

**By:** Thinking Machines Lab · **Task:** image-text-to-text · **Architecture:** Mixture-of-Experts, ~26.4B total parameters · **License:** Apache-2.0 · **Released:** 17 November 2026 · **Likes:** 6,599

New labs rarely trend in their first two weeks; Inkling-2-Mini did. It is a multimodal MoE model — image and text in, text out — released openly under Apache-2.0. The ecosystem moved fast around it: Unsloth's GGUF build alone passed 3.6 million downloads, and community variants (including one by AtomicChat) filled the trending list all week, which is usually the sign of a model people are genuinely experimenting with rather than just bookmarking.

**Practical applications.** Local multimodal assistants, image understanding in privacy-sensitive settings (everything runs on your machine with the GGUF build), and MoE research at a manageable scale.

**Hardware.** The full model suits a well-equipped workstation or server GPU; the GGUF quantised builds are the realistic route for consumer hardware.

**Try it (full model):**

```python
from transformers import pipeline

pipe = pipeline("image-text-to-text", model="thinkingmachines/Inkling-2-Mini")
print(pipe("diagram.png", text="Explain this diagram in simple words."))
```

### 3. [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)

**By:** Lightricks · **Task:** image-to-video (also text-to-video and audio-video generation) · **License:** custom LTX license (listed as "other" on the Hub — read it before commercial use) · **Likes:** 13,844 · **Downloads:** 3,088,512

**Parameters:** not disclosed in the Hub API data at research time.

LTX-2.5 is the most-liked model in this week's trending set, and it points at where open video generation is heading: not just text-to-video, but a family of connected tasks — image-to-video, video-to-video, and audio-video generation in one model line. Three million downloads in a field where most video models are API-only demos is a statement about demand for video generation you can run yourself.

**Practical applications.** Animating product photos and artwork, short marketing clips, storyboarding, and video experiments inside tools like ComfyUI.

**Hardware.** The card data available through the API does not state a VRAM requirement; video diffusion models are GPU-heavy in practice, so budget for a modern high-VRAM GPU.

**How to use it.** Load it through the diffusers-based tooling or ComfyUI nodes described on the model card.

### 4. [apple/DepthPro2](https://huggingface.co/apple/DepthPro2)

**By:** Apple · **Task:** depth estimation (metric depth, image and video) · **License:** listed as "other" on the Hub — check the card's terms before use · **Likes:** 1,391

**Parameters and downloads:** parameter count is not published in the Hub API data, and the download counter was still at zero on the research date — this listing is brand new, which is itself the news.

Depth estimation sounds narrow until you list what depends on it: AR, robotics, photo effects, 3D reconstruction and autonomous systems all need to know how far away things are. DepthPro2 estimates *metric* depth — real-world distances, not just relative ordering — from a single camera, for images and video. An Apple research model released openly is always worth a look, because Apple's open releases tend to be production-minded rather than demo-minded (my analysis).

**Practical applications.** Robotics perception, AR measurement features, video post-production effects, and 3D scene reconstruction pipelines.

**How to use it.** Through the `depth-pro-2` library integration documented on the model card.

### 5. [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)

**By:** Prism ML · **Task:** text generation · **Format:** GGUF for llama.cpp · **Weights:** ternary (~2-bit) · **License:** Apache-2.0 · **Downloads:** 473,980

This is the most technically interesting release of the week (my pick). Bonsai takes a 27B-class language model and stores its weights in ternary form — roughly two bits per weight instead of sixteen. The arithmetic is the story: at ~2 bits per weight, a 27B model's weights shrink to roughly 7 GB, which is phone-and-laptop territory, for a model class that normally needs a server. Its Hub tags tell you the intended use: on-device, agentic, tool-calling, with speculative decoding support.

**Practical applications.** Fully offline assistants, privacy-first on-device features, and experimenting with how far quantisation can go before quality collapses.

**Hardware.** Designed for on-device and consumer hardware via llama.cpp (CUDA and Metal backends).

**Try it:**

```bash
# Download the GGUF file from the model page, then:
llama-cli -m Ternary-Bonsai-2.5-27B.gguf -p "Explain recursion in two lines."
```

---

## C. Trending Hugging Face Datasets

### 1. [nvidia/simready-assets](https://huggingface.co/datasets/nvidia/simready-assets)

**By:** NVIDIA · **License:** CC-BY-4.0 · **Likes:** 1,936 · **Downloads:** 1,293,018

**What it is.** A collection of simulation-ready 3D assets, published as part of NVIDIA's SimReady programme, which brings together OEM-curated datasets for building simulations. In plain terms: 3D objects that are prepared to behave properly inside a simulator, not just look right in a viewer.

**What type of data.** 3D simulation assets for robotics and physical-AI environments.

**Use cases.** Training and testing robots in simulation before touching real hardware, building digital twins, and generating synthetic environments for embodied-AI research. Simulation data is the bottleneck for physical AI right now, which is why a million-plus downloads for an assets dataset is a meaningful signal.

**Access.** Download from the dataset page under CC-BY-4.0 (attribution required).

```python
from huggingface_hub import snapshot_download

snapshot_download(repo_id="nvidia/simready-assets", repo_type="dataset")
```

### 2. [Vyber07/cyber-security](https://huggingface.co/datasets/Vyber07/cyber-security)

**By:** Vyber07 · **License:** Apache-2.0 · **Likes:** 2,320 · **Downloads:** 115,805

**What it is.** A cybersecurity knowledge base assembled for AI training. The creator describes it as covering all domains of cybersecurity at depth — the kind of corpus you would use to teach a general model the language and facts of security work.

**Size and format.** The Hub API did not expose a clean row count for this dataset at research time; check the dataset card for the current file layout before building a pipeline around it.

**Use cases.** Fine-tuning or continued pre-training of security-focused assistants, retrieval corpora for security RAG systems, and evaluation material for security knowledge. If you build or fine-tune anything in the security space, this is the week's obvious starting point.

**Access.** Load it directly with the datasets library:

```python
from datasets import load_dataset

ds = load_dataset("Vyber07/cyber-security")
print(ds)
```

### 3. [Angais/pixel-art-atlas-1.4m](https://huggingface.co/datasets/Angais/pixel-art-atlas-1.4m)

**By:** Angais · **License:** CC0-1.0 (public domain) · **Likes:** 853 · **Downloads:** 84,125

**What it is.** 1,409,404 synthetic game sprites with English captions, covering 6,194 training subjects. Every sprite is a native 16×16 image with a transparent background — deliberately tiny, consistent and game-ready.

**What type of data.** Image–caption pairs of pixel-art sprites, synthetically generated.

**Use cases.** Training or fine-tuning pixel-art generators, game-jam and indie-game prototyping, and image-captioning experiments at a friendly scale. The CC0 license is the quiet headline here: no attribution, no restrictions — you can ship a commercial game with assets derived from it.

**Access.**

```python
from datasets import load_dataset

ds = load_dataset("Angais/pixel-art-atlas-1.4m")
print(ds["train"][0])
```

---

## D. Weekly Highlights

**Most interesting GitHub project: [alibaba/open-code-review](https://github.com/alibaba/open-code-review).** Plenty of tools trend; few arrive with a credible answer to "why should a big team trust this?" The hybrid design — deterministic checks where rules suffice, an LLM only where judgement is needed — is how AI code review grows up.

**Most useful AI model: [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B).** Multimodal, Apache-2.0, self-hostable size, and 5.6 million downloads of evidence that developers agree.

**Most interesting dataset: [nvidia/simready-assets](https://huggingface.co/datasets/nvidia/simready-assets).** Physical AI is starving for simulation data, and NVIDIA is quietly becoming its main supplier. Watch this space — it is where the robotics wave gets built.

**The trends to take away (my analysis):**

1. **Skills are the new plugins.** Six of this week's ten trending GitHub projects are skills, MCP servers or agent protocols. The ecosystem is standardising how agents learn new abilities — and the standard is winning across rival vendors (Google's skills work in Claude Code; Obsidian's skills work anywhere).
2. **Multimodal is the default now.** Three of the five trending models take images in. A text-only flagship would be the odd one out in late 2026.
3. **Small is a feature.** A ternary 27B model that fits in ~7 GB and an MoE "Mini" from a new lab trended alongside the heavyweights. The race is shifting from biggest to *most capable per gigabyte* — a theme I keep coming back to on this blog, from [an LLM written in pure assembly](/posts/llm-asm-qwen3-pure-assembly-guide/) to this week's on-device releases.

**What to explore next week.** Give one skill from this list an honest hour — last30days-skill if you research anything for a living, chrome-devtools-mcp if you build for the web. And if you have a spare GPU evening, the ternary Bonsai experiment is the cheapest way to understand where local AI is heading. For a different kind of weekend project, last week's post on [ScarlettPort, the Xbox Series X|S compatibility layer](/posts/scarlettport-xbox-series-x-games-on-pc-guide/), is still fresh.

---

*Open Source & AI Radar is a weekly series published every Saturday night, covering the previous week in open source and AI. Sources: [GitHub Trending](https://github.com/trending), the GitHub API, [Hugging Face Models](https://huggingface.co/models?sort=trending) and [Hugging Face Datasets](https://huggingface.co/datasets?sort=trending). Edition 2 arrives next Saturday.*
