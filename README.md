# 👋 Hi, I'm Victor

Full-stack developer at a manufacturing company in southern Brazil. In 2026 I shipped **~2,000 commits across 20 internal repositories**: a BI platform with its own DAX engine that runs imported Power BI reports, an on-premise AI assistant (RAG, voice, agents), a Rust + Tauri desktop app, an IDE built on Code-OSS, and the shop-floor apps that run on tablets and TVs. I also built, solo, a full sales-to-installation ERP for a garage-door company.

> Most of my work lives in a private company GitLab, so the contribution graph here doesn't show it.

## 🌱 About Me
- Passionate about solving complex problems: optimization, heuristics and TSP 🔍
- Built games in Assembly (Blackjack 🃏)
- Working across the stack: **frontend, backend, databases, desktop apps and AI**
- Spent the last years on industrial systems: production floor apps, ERP integrations, real-time dashboards and AI assistants
- Always learning and improving with every commit

## 🛠️ Tech Stack
- **Frontend:** Vue 3, Vuetify, Pinia, TypeScript, Tailwind, Vite, React (also maintained a Vue 2 → Vue 3 migration, screen by screen)
- **Backend:** Node.js, Express, NestJS, Python (FastAPI, Celery), PHP, WebSocket (real-time rooms and events), BullMQ
- **Desktop:** Rust + Tauri 2 (secure token storage, streaming, camera and local speech recognition)
- **Databases:** Oracle (19c / 12c+), PostgreSQL + pgvector, DuckDB, MySQL, Redis
- **AI:** RAG on-premise (vLLM, embeddings, semantic cache), LLM agents with tool calling, deterministic engines + LLM narration
- **Infra:** Docker / docker-compose, PM2 cluster, Nginx, Git and GitLab CI, OpenTelemetry, Linux and Windows
- **Others:** Assembly RISC-V, VHDL, Python scripting, three.js, Obsidian for technical knowledge bases

###

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="javascript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="40" alt="typescript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" height="40" alt="vue logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="40" alt="react logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="40" alt="nodejs logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nestjs/nestjs-original.svg" height="40" alt="nestjs logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" height="40" alt="express logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/python/3776AB" height="40" alt="python logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="40" alt="fastapi logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" height="40" alt="rust logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tauri/tauri-original.svg" height="40" alt="tauri logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" height="40" alt="oracle logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="postgresql logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" height="40" alt="redis logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="docker logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="git logo"  />
</div>

###

## 🚀 Highlighted Projects

- **BI platform with its own DAX engine.** Imports Power BI reports and runs them on NestJS + PostgreSQL/DuckDB: CALCULATE/SUMX, calculated tables, relationships, scheduled ETL, row-level security via Active Directory, PDF/PPTX/XLSX export and an AI assistant that builds dashboards.
- **AI assistant for the shop floor.** Desktop and web assistant with streaming chat, tool calling, screen and workflow builders, voice and avatar, and an agent system that reads and acts on ERP data. The desktop app is built with Rust + Tauri 2 and includes secure token storage, camera-based gesture control and local speech recognition with whisper.cpp.
- **On-premise AI platform.** RAG over corporate documents, 100% self-hosted: FastAPI, Celery queues, pgvector (HNSW), Redis semantic cache, vLLM serving, Langfuse observability and an admin panel.
- **Proactive production agents.** Services that watch live production data, learn patterns, warn before problems happen and explain why. The numbers come from a deterministic engine (SQL, rules and linear models). The LLM only interprets and writes the narrative, so it never invents figures.
- **Editor with integrated Git, GitLab and Redmine.** An IDE built on Code-OSS with merge requests, branch creation, Oracle console with safety warnings, and a multi-model AI chat. Shipped with installers for Windows, Ubuntu and Fedora and automatic updates.
- **Industrial front-end migration.** Vue 2 → Vue 3, screen by screen, with both front-ends running side by side: unmigrated routes are served by the legacy app, migrated ones by the new one.
- **Real-time shop-floor screens.** Tablet, handheld scanner and TV screens with machine time tracking and OEE dashboards over WebSocket, plus a label print server (ZPL generation, per-printer queues with guaranteed delivery).
- **Sales ERP for a garage-door company (freelance).** Quote → order → production order → installation, a PWA for installers, server-side PDFs sent via WhatsApp, commissions, receivables, daily backups and a three.js 3D door simulator with AR. Runs on shared hosting (PHP + MySQL, no framework).
- **Cross-platform VPN client (Linux, Rust).** IPsec IKEv1 with XAUTH and PSK via Libreswan, MTU tuning, DNS setup and automatic reconnection. Kept with a privileged helper behind polkit.
- **Automated explainer videos.** Python pipeline that generates narrated videos (neural TTS, animated character, recreated app screens) rendered with ffmpeg.
- **Remote access.** Fork of RustDesk (Rust + Flutter) with its own build and packaging setup.

## 🧠 What I've Learned

- **Real-world ERP integration:** SOAP services, Oracle schemas I don't own (no DDL, only careful reads and binds), and writing business logic on top of tables I can't change.
- **Production-grade Oracle:** bind variables, error catalogs for recurring issues, MAX()+1 race conditions with retry (since sequences weren't an option), and read-only transactions for analytics.
- **Clusters and state:** PM2 cluster pitfalls (cron jobs running once per instance, pool sizing, sticky sessions), idempotent operations and transaction ordering when a print or stock action can fail halfway.
- **Silent failures in UI frameworks:** a catalog of Vuetify 4 traps that fail without an error message, such as unknown props becoming loose attributes.
- **Architecture discipline:** layered routes → controllers → services → SQL, shared design system components, numbered and dated architecture decision records, and i18n checked at build time.
- **AI in production:** RAG measurement, tool schemas with hard size limits (an oversized schema silently disappears, so it's measured), AI-generated screens and agents, and keeping numbers out of LLM hands.
- **Testing and process:** test categories (unit, integration, security, load) run as pre-commit hooks, validating external integrations with a real account before adding them to a tool catalog, and incremental migration instead of big-bang rewrites.
- **Knowledge management:** an Obsidian vault as a second brain, with system maps, pitfalls, patterns and session handoffs between AI sessions.

## 📫 Find me at
- GitHub: [dcVictor](https://github.com/dcVictor)
- LinkedIn: [VictorDeConto](https://linkedin.com/in/victor-neymar-de-conto-740832243)

---
✨ *"Debugging life one commit at a time."*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcVictor/dcVictor/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dcVictor/dcVictor/output/pacman-contribution-graph.svg">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/dcVictor/dcVictor/output/pacman-contribution-graph.svg">
</picture>
