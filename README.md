## Vinícius Freire

GenAI engineer · LLM systems, document intelligence and evaluations · Python. Belém, Brazil (UTC-3).
Open to remote contract work.

[Portfolio](https://prinny2.github.io) · [GenAI work](https://prinny2.github.io/genai.html) · [LinkedIn](https://www.linkedin.com/in/viniciuspaesfreire/) · [Resume (PDF)](https://prinny2.github.io/vinicius-freire-resume.pdf) · vpaes.freire02@gmail.com

I build LLM systems that have to be right. In 2026 I built and ran three products on my own, from the data pipeline to billing and deploy, directing AI coding agents (Claude Code, Codex) through reviewed pull requests.

---

### LLM systems, in one screen

| System | What the model does | What checks it | Result |
|---|---|---|---|
| **Grounded answers** (Orquestra) | A local LLM explains a result from a fact pack built by code | Every number and citation must be in the pack; otherwise it abstains or falls back to the deterministic answer | 30-case eval: 0.967 faithfulness, 0 wrong abstentions, every adversarial case handled in the final answer · [design](https://github.com/prinny2/resonanza-architecture/blob/main/docs/grounded-answers.md) |
| **Document reading** (Orquestra) | OCR of ~52k scanned reports; Claude vision and a LoRA-tuned Qwen3-4B read the hard tables | Totals printed on the report; a test set frozen with SHA-256 | Accuracy 0.37 → 0.68, invented numbers 214 → 32 against the base model |
| **Sales replies** (LeadBellus) | OpenAI → Claude → Gemini write WhatsApp replies | A deny-list and an unsourced-fact detector, then one rewrite, then safe text | 185 test cases on the AI layer |
| **Exam engine** (personal) | Models write and review questions | Every quoted statute is matched word for word in the source; three blind LLM reviewers | One batch of 234: 203 approved, 27 corrected, 4 discarded |

Architecture, decisions and limits: [prinny2.github.io/genai.html](https://prinny2.github.io/genai.html).

---

### Projects

**ResonAnza** · Python, FastAPI, scikit-learn, SwiftUI, Apple Vision, Ollama · [resonanza.com.br](https://resonanza.com.br) · code private; architecture and a tested Horner module in [resonanza-architecture](https://github.com/prinny2/resonanza-architecture)
An AI geoscience platform that turns decades of public oil-exploration records into groundwater maps near Brazil's onshore oil fields. Orquestra is the machine that does the reading.

- **Data (16/12/2026):** 52,752 documents from the oil regulator's (ANP) well folders, read by OCR; 20,521 well-log files; 157,282 water wells from the national groundwater registry (SIAGAS); 24 onshore basins. (Earlier snapshot of 08/12/2026 listed 52,564 ANP documents covering 17,695 wells and 156,075 SIAGAS wells.)
- **Açu aquifer map, Potiguar basin:** top, base and thickness on a 1-km grid, from formation tops in 451 oil wells. Spatial cross-validation with 15-km blocks: 24 m median error on the top. Against published studies the base and thickness are off by about 84 m, reported as is. The 90% intervals were calibrated to about 89% coverage, and the map ranks where the next measurement would cut uncertainty most.
- **Well integrity, as a documentation gap:** in 447 wells the file records the Açu top; only 67 also document casing below that point. Cement covering the top is documented in 2. This is a gap in the public records, not evidence of contamination. (Corrected 15 Dec 2026 from an earlier figure of ~63 of ~7,600.)
- **Geothermal gradients:** bottom-hole temperatures read from 4,236 wells; 2,910 remained after quality control, giving about 26–29 °C/km in the main basins (preliminary), replacing an old verdict that rested on 5–12 wells.
- **In progress:** a hydrochemical base built from formation-test water analyses (about 7,000 reports from ~1,738 wells).
- **Negative result, kept on the record:** salinity read from well logs does not yet beat depth alone.
- **The machine:** runs unattended on a Mac. OCR with Apple Vision, a local LLM (qwen3:8b) behind code guards, blind tests, an uncertainty label on every number (measured, estimated or inferred), a deploy that updates itself after each merge, an encrypted daily backup and a phone panel.

Study stage, no paying customers yet.

<img src="assets/mapa-acu-2026-12-08.png" alt="Açu aquifer, Potiguar basin: depth to top, thickness and 90% uncertainty on a 1-km grid, with the 451 wells that have a formation top" width="100%">

*Açu aquifer on a 1-km grid: depth to top, thickness, and uncertainty of the top (labels in Portuguese).*

**[LeadBellus](https://github.com/prinny2/leadvitta-app)** · Next.js 16, React 19, TypeScript, Firestore, Stripe · [leadbellus.com.br](https://www.leadbellus.com.br)
WhatsApp sales replies for aesthetic clinics, written by AI. LLM fallback chain across OpenAI, Claude and Gemini with timeouts and retries, then compliance checks on every reply (no guaranteed results, diagnoses, or prices and policies the model made up). Stripe subscriptions in live mode with idempotent webhooks, WhatsApp through Meta's Cloud API and Z-API. Runs in Docker behind Caddy, deployed by GitHub Actions on every push to main. **400+ Vitest tests** with every network call mocked. Live (currently on pause), pre-revenue.

**[lead-intelligence](https://github.com/prinny2/lead-intelligence)** · Python, FastAPI · open source
Lead qualification for solar installers: a rules engine that returns `accept`, `review` or `reject` with a list of reasons you can audit, plus a FastAPI layer with LLM scoring (Gemini, then Claude). The core has no external dependencies: clone and run in under a minute.

> ResonAnza's product code is private; the [architecture repo](https://github.com/prinny2/resonanza-architecture) explains how it works, and I can walk through the code in an interview.

---

### Stack

| | |
|---|---|
| Languages | Python, TypeScript, JavaScript, SQL |
| Backend | FastAPI, SQLAlchemy, Typer, Node.js |
| Frontend | React, Next.js, Tailwind, SwiftUI |
| Data | PostgreSQL, SQLite, Firestore, pandas, NumPy, scikit-learn (Gaussian processes, gradient boosting) |
| AI | OpenAI, Anthropic and Gemini APIs (structured output, vision, Batches, prompt caching), Ollama, LoRA fine-tuning (MLX), Apple Vision OCR, Azure Document Intelligence; Claude Code and Codex daily |
| Cloud and ops | AWS (EC2, Lightsail), Google Cloud Run, Firebase, Docker Compose, Caddy, GitHub Actions |
| Testing | pytest, Vitest, ruff |

---

### Em português

Engenheiro de IA e dados em Belém (PA). Em 2026 construí sozinho a ResonAnza (plataforma de IA em geociência que transforma décadas de registros públicos da exploração de petróleo, da ANP, e os poços d'água do SIAGAS em mapas de água subterrânea perto dos campos de petróleo em terra; primeiro resultado: o mapa do aquífero Açu na Bacia Potiguar), o LeadBellus (SaaS no ar com Stripe) e o lead-intelligence (open source). Disponível para contratos remotos PJ.
