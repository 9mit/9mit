<div align="center">
  <h1>Naumit Agarwal</h1>
  <p><strong>CS Engineer · Full-Stack Architect · Product Builder</strong></p>
  <p>Computer Science Engineer and Full-Stack Architect focused on designing, hardening, and shipping production software systems and low-latency AI applications.</p>
  <p>
    <a href="https://www.linkedin.com/in/naumit-agarwal-09bb50381"><img src="./assets/badges/linkedin.svg" height="20" alt="LinkedIn" /></a>
    <a href="https://naumit.duckdns.org"><img src="./assets/badges/portfolio.svg" height="20" alt="Portfolio" /></a>
    <a href="mailto:naumitagarwal17@gmail.com"><img src="./assets/badges/email.svg" height="20" alt="Email" /></a>
    <a href="https://codesamjho.online"><img src="./assets/badges/codesamjho.svg" height="20" alt="CodeSamjho" /></a>
    <a href="https://chromewebstore.google.com/detail/cmlnnkijfgoacpjiffnnimkmknhbjdif?utm_source=item-share-cb"><img src="./assets/badges/volumify.svg" height="20" alt="Volumify" /></a>
    <img src="https://komarev.com/ghpvc/?username=9mit&amp;color=244b60&amp;style=flat-square&amp;label=Profile+Views" height="20" alt="Profile Views" />
  </p>
  <br />
  <img src="./assets/gif.gif" width="340" alt="Developer workstation" />
</div>

## Overview

* **AI Evaluation &amp; Reliability:** Evaluating and optimizing LLM pipelines for faithfulness, contextual precision, and hallucination mitigation across production workloads.
* **Production Software Engineering:** End-to-end architecture and deployment of [CodeSamjho.online](https://codesamjho.online) (multi-language AST code visualization platform) and [Volumify](https://chromewebstore.google.com/detail/cmlnnkijfgoacpjiffnnimkmknhbjdif?utm_source=item-share-cb) (serving 5,000+ active users).
* **Resilient Inference Infrastructure:** Circuit-breaker fault tolerance across Groq LPU, vLLM, and Deepgram, paired with Redis (Upstash) rate limiting, Cloudflare edge security, and hardened Nginx reverse proxies.
* **Local-First &amp; Edge Systems:** Privacy-preserving local architectures using Small Language Models (SLMs), on-device audio DSP, and native desktop runtimes (Tauri and Rust).

## Featured Projects

### 01. CodeSamjho — Multi-Language Code Visualization Platform

<p><a href="https://codesamjho.online"><img src="./assets/badges/proj-codesamjho.svg" height="22" alt="Live Product — codesamjho.online" /></a></p>

An interactive developer-education platform that visualizes step-by-step code execution flow across six programming languages (Python, JavaScript, Java, C++, C, and SQL) via a custom AST instrumentation engine with real-time memory and call stack tracing.

| Architectural Layer | Implementation |
| :--- | :--- |
| **Frontend &amp; UI** | Next.js, React, TypeScript, Tailwind CSS, Monaco Editor |
| **Backend &amp; Persistence** | Next.js API Engine, Prisma ORM, Serverless PostgreSQL (Neon) |
| **Runtime &amp; Sandbox** | Multi-language isolated execution sandbox, AST execution trace generators |
| **AI Inference** | Groq LPU API with circuit-breaker failover and fallback logic |
| **Edge &amp; Infrastructure** | Linux VPS (Debian), Docker Compose, Redis (Upstash) rate limiting, Nginx SSL, Cloudflare CDN/WAF |

### 02. Volumify — Browser Audio Amplifier and Equalizer (5k+ Users)

<p><a href="https://chromewebstore.google.com/detail/cmlnnkijfgoacpjiffnnimkmknhbjdif?utm_source=item-share-cb"><img src="./assets/badges/proj-volumify.svg" height="22" alt="Chrome Web Store — 5k+ Users" /></a></p>

A browser extension that amplifies and equalizes HTML5 audio and video streams up to 500% using direct Web Audio API gain node processing.

* **5,000+ Active Users:** Used across YouTube, Netflix, Prime Video, and Twitch.
* **Audio Fidelity:** Real-time dynamic range compression and equalizer filter nodes to boost output without clipping or distortion.
* **Lightweight Footprint:** Minimal overhead with instant tab-level audio control.

### 03. CodeBuddy — Browser-Native GitHub Repository Analyzer

<p><a href="https://githubrepoanalyser.netlify.app"><img src="./assets/badges/proj-codebuddy-live.svg" height="22" alt="Live App" /></a> <a href="https://github.com/9mit/Github_Repo_Analyzer"><img src="./assets/badges/proj-codebuddy-src.svg" height="22" alt="Source Code" /></a></p>

A browser-native repository analysis platform operating without dedicated server overhead. Connects directly to the GitHub REST API and uses Groq-accelerated LLaMA models for contextual codebase Q&amp;A.

* **Tech Stack Detection:** Parses dependencies and package manifests across 25+ frameworks.
* **Repository Scoring:** Evaluates code churn, commit frequency, and documentation depth.
* **Side-by-Side Comparison:** Supports comparing multiple repositories or developer profiles simultaneously.

### 04. PrepAI — Multimodal Voice AI Technical Interview Coach

<p><a href="https://huggingface.co/spaces/Spidercraft01/prepai-advanced-interview-platform"><img src="./assets/badges/proj-prepai-demo.svg" height="22" alt="Live Demo" /></a> <a href="https://github.com/9mit/PrepAI"><img src="./assets/badges/proj-prepai-src.svg" height="22" alt="Source Code" /></a></p>

A containerized interview preparation platform combining real-time voice interaction (Groq Llama 3.3 and Neural TTS) with local resume parsing and skill diagnostics, deployed on Hugging Face Spaces via Docker.

* **Real-Time Voice Coaching:** Low-latency conversational audio engine simulating technical screening interviews.
* **Candidate Analytics:** Skill radar diagnostics, code feedback, and structured performance summaries.

### 05. LIFE-OS — Privacy-First Offline Daily Life Assistant

<p><a href="https://github.com/9mit/LIFE-OS"><img src="./assets/badges/proj-lifeos-src.svg" height="22" alt="Source Code" /></a></p>

A privacy-focused, browser-based personal operating system for daily routines, habit tracking, and task management operating entirely offline with zero external network calls, built with TypeScript and React.

* **100% Local-First:** Data, schedules, and analytics are stored locally in the browser.
* **Productivity Engine:** Integrated habit analytics, task dependency chains, and offline dashboarding.

## Technical Skills

**Languages &amp; Systems**

<p><img src="./assets/tools/arsenal-languages.svg" width="416" alt="Python, TypeScript, JavaScript, Rust, C++, C, PostgreSQL, HTML, CSS, Bash" /></p>

**GenAI, LLM Infrastructure &amp; Machine Learning**

<p><img src="./assets/badges/ai-pytorch.svg" height="20" alt="PyTorch" /> <img src="./assets/badges/ai-tensorflow.svg" height="20" alt="TensorFlow" /> <img src="./assets/badges/ai-groq.svg" height="20" alt="Groq LPU" /> <img src="./assets/badges/ai-hf.svg" height="20" alt="Hugging Face" /> <img src="./assets/badges/ai-rag.svg" height="20" alt="RAG Pipelines" /> <img src="./assets/badges/ai-chromadb.svg" height="20" alt="ChromaDB" /> <img src="./assets/badges/ai-langchain.svg" height="20" alt="LangChain" /></p>

**Frontend &amp; User Interfaces**

<p><img src="./assets/tools/arsenal-frontend.svg" width="247" alt="Next.js, React, Tailwind CSS, Vite, Redux, Sass" /></p>

**Backend &amp; Data Persistence**

<p><img src="./assets/tools/arsenal-backend.svg" width="289" alt="FastAPI, Node.js, Express, Prisma, MongoDB, SQLite, Redis" /></p>

**Cloud, DevOps, Infrastructure &amp; Native**

<p><img src="./assets/tools/arsenal-devops.svg" width="374" alt="Docker, Nginx, Linux, Cloudflare, Git, GitHub, GitHub Actions, Postman, Tauri" /></p>

## Collaboration

Open to engineering collaborations on production AI systems, low-latency infrastructure, and full-stack software.

<p>
  <a href="https://www.linkedin.com/in/naumit-agarwal-09bb50381"><img src="./assets/badges/linkedin.svg" height="22" alt="LinkedIn" /></a>
  <a href="https://naumit.duckdns.org"><img src="./assets/badges/portfolio.svg" height="22" alt="Portfolio" /></a>
  <a href="mailto:naumitagarwal17@gmail.com"><img src="./assets/badges/email.svg" height="22" alt="Email" /></a>
</p>
