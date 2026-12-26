# Leslie0319

I’m a graduate student in cryptography at the **University of Chinese Academy of Sciences (UCAS)**. My research interests center on **large language model (LLM) architectures** and **cryptanalytic model extraction (CME)**. I’m particularly interested in how interactions between attention and feed-forward layers within a Transformer block affect parameter recovery.

I founded **Zero Matrix Technology**, where I work on software projects involving full-stack development, automation, and data tooling.

## Featured Projects

### 🌇 [Afterglow · 余晖](https://github.com/Leslie0319/Afterglow)

Afterglow controls the illuminated Apple logo on [supported MacBook Pro models](https://github.com/Leslie0319/Afterglow/blob/main/Docs/Hardware.md) from the macOS menu bar. Set a steady glow, let it breathe, or tap out a rhythm to loop and share.

**Engineering highlights**

- A short text code stores the gaps between taps. Try `AG1/480-480-1200` for three flashes followed by a longer pause.
- A feedback loop adjusts each fade to the logo’s current brightness without changing display settings.
- The lid light and the SwiftUI preview share a timing engine, so you can try the same patterns on other Macs.

**Tech:** `Swift` · `SwiftUI` · `Swift Package Manager`

---

### ⏱️ [Time Partner](./projects/time-partner.md)

An investment tracking and recurring-investment planning product designed for long-term investors. The iOS version is nearing launch, with Android planned to follow.

**Engineering highlights**

- iOS-first client architecture, with Android planned as the next platform
- End-to-end workflows for portfolio tracking, recurring-investment plans, transactions, and statistics
- Local-first data model with valuation- and drawdown-based calculation tools

**Tech:** `uni-app` · `Vue 3` · `TypeScript` · `NestJS` · `PostgreSQL`

---

### ◼️ [Zero Matrix](./projects/zero-matrix.md)

An engineering and content-infrastructure project covering a company website, structured financial-content standards, deterministic validation/rendering pipelines, and local automation tooling.

**Engineering highlights**

- Structured-data-first content pipeline with schema validation and explicit quality gates before rendering
- Deterministic, versioned generation pipeline for reproducible PNG/ZIP outputs with manifest-based traceability
- AI-assisted workflow that separates generation from data verification, keeping high-risk facts under explicit human review

**Tech:** `Astro` · `TypeScript` · `Node.js` · `Zod` · `Cloudflare Workers` · `GitHub Actions`

Private repository family with public overviews:

- [`zero-matrix-company`](./projects/zero-matrix-company.md)
- [`zero-matrix-web`](./projects/zero-matrix-web.md)
- [`zero-matrix-finance-content`](./projects/zero-matrix-finance-content.md)
- [`zero-matrix-content-tools`](./projects/zero-matrix-content-tools.md)

---

## Earlier Academic Project

### 🐦 [Wildlife Vocalization Monitoring and Identification System](./projects/wildlife-vocalization.md)

A deep-learning-based academic project covering wildlife audio dataset construction, audio-event/species recognition, model serving and a full-stack web workflow for uploading audio and presenting recognition results.

**Tech:** `Python` · `FastAPI` · `Spring Boot` · `Vue 3` · `MySQL`

---

## Selected Practice

These are smaller learning and engineering-practice repositories rather than standalone products.

- **[Xianyu AutoAgent Practice](https://github.com/Leslie0319/XianyuAutoAgent)** — Reproduced and ran an open-source AI customer-service agent for Xianyu, then refined prompts for intent classification, bargaining, technical support and general replies.
- **[Pytest API Automation Practice](https://github.com/Leslie0319/Automated-testing-framework-based-on-pytest)** — Practice based on an open-source Pytest automation framework, mainly covering local setup, dependency/version compatibility, Mock service integration, test execution and debugging.

Other public repositories may contain study notes, smaller experiments or reproductions and are not highlighted as representative projects here.


## Repository Visibility
Selected project overviews are public; source repositories may remain private.
