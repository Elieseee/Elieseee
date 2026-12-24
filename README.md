# Hi, I'm Elieseee

**Full-Stack & AI Engineer** — Building developer tools, AI agents, web apps & interactive systems.

I design and ship production-ready software from first principles: clean architecture, strict typing, automated tests, and live usable interfaces.

---

## Featured Projects

| Project | Stack | Description |
|---|---|---|
| **[kestrel](https://github.com/Elieseee/kestrel)** | `TypeScript` `Node 22` `SQLite WAL` `React 19` `Playwright` | **Flagship v1.0** — Local-first OpenAI-compatible HTTP/SSE proxy, header redaction, embedded SQLite WAL trace ledger, live Replay & LCS word-diff Studio (*Swiss Editorial Warm Paper* design system + `motion`), deterministic `kestrel eval` YAML CLI (JSON Schema, regex, cost/TTFT gates, JUnit XML), 20 unit/integration tests + 4 Playwright E2E tests (desktop & mobile). [**Release v1.0.0**](https://github.com/Elieseee/kestrel/releases/tag/v1.0.0) |
| **[repolens](https://github.com/Elieseee/repolens)** | `Python 3.10+` `AST` `GitHub Action` `SARIF 2.1.0` | **Flagship v2.0** — Zero-dependency static analysis platform & reusable Action (`uses: Elieseee/repolens@v2`): cycle/coupling analysis, clone detection, Git churn risk, baseline gating, 14 redacted security rules, PyPI-ready (`py.typed`), HTML v2 dashboard (`100/100 A+`, 61 tests). [**Live Report**](https://elieseee.github.io/repolens/) |
| **[pulsegrid](https://github.com/Elieseee/pulsegrid)** | `TypeScript` `React 19` `Vite` `Canvas` | Interactive distributed systems simulator with **Circuit Breakers**, **Retry Storms**, **HPA auto-scaling**, live `p50/p95/p99` telemetry, chaos engineering, URL sharing, and Mermaid/JSON export. [**Live Demo**](https://elieseee.github.io/pulsegrid/) |
| **[void-drift](https://github.com/Elieseee/void-drift)** | `TypeScript` `Canvas 2D` `Web Audio` `Vitest` | 60 FPS tactical orbital roguelite with a decoupled deterministic simulation engine, procedural Web Audio SFX, 5 enemy archetypes, boss fights, and upgrade drafts. [**Play Live**](https://elieseee.github.io/void-drift/) |
| **[envvault](https://github.com/Elieseee/envvault)** | `TypeScript` `Node.js` `AES-256-GCM` `CLI` | Zero-dependency CLI & library for `AES-256-GCM` encrypted `.env.vault` files (`scrypt` KDF), strict `.env.schema` validation, drift detection, security doctor, and zero-disk runtime injection. |
| **[sentinel-ops](https://github.com/Elieseee/sentinel-ops)** | `TypeScript` `SQLite WAL` `React 19` `Docker` `GHCR` | **Flagship v2.0** — 5-package SRE & observability monorepo (`~10,300 LOC`, 66 tests / 19 suites): HTTP/TCP/DNS/TLS probing, SLO burn-rate, persistent webhook DLQ replay, RBAC + scoped API keys, Public Status Page, Markdown post-mortems, Monitoring-as-Code CLI & SDK, Prometheus `/metrics`, benchmarks & 4 ADRs. [**Live Demo**](https://elieseee.github.io/sentinel-ops/) |

---

## Core Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Web & Interactive**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![HTML5 Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?style=flat-square&logo=html5&logoColor=white)

**AI & Automation**

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

**Tooling & Quality**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)

---

## Engineering Principles

- **Strict by default** — Static typing (`mypy --strict`, TypeScript `strict`), zero lint warnings, zero dead code.
- **Verified in CI** — Every repository ships with automated unit tests and GitHub Actions workflows on day one.
- **Security-conscious** — Redacted findings, zero hardcoded credentials, minimal runtime dependencies.
- **Ship complete** — Clean READMEs, MIT licensing, versioned releases, and live demos whenever the product is visual.
