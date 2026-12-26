# Engineering notes and benchmarks

[Return to the live demos](https://prinny2.github.io/?utm_source=github#demos)

## Engineering highlights

- **Grounded answers.** A local LLM answers only from a fact pack built by code. A verifier rejects any number or citation that is not in the pack, and on failure the deterministic answer is shown. On a 30-case evaluation (answerable, unanswerable, adversarial): 29 of 30 model answers passed the verifier, an automatic check accepted 20 of the 24 final answers it could score, no answerable question was refused, and all 4 adversarial cases were handled in the final answer. [Design notes](https://github.com/prinny2/resonanza-architecture/blob/main/docs/grounded-answers.md)
- **Documents at scale.** About 52,700 PDFs processed from about 17,700 well folders, with OCR (Apple Vision, in Swift) on the 19,900 or so that are scans: more than 1.2 million pages. Extracted water analyses, formation tops and temperatures keep their file, page and source excerpt.
- **Measure before paying.** A small trial on doubtful digits favored Azure Document Intelligence over Apple Vision (64% against 31%), so only those pages went to the paid tier: 2,702 pages for US$26. On that full run the margin was smaller: 54% against 32%. Claude vision through the Batches API: 621 requests, 0 errors; of 729 candidate values, 377 were accepted. The meq/L value printed on the same line validated 360 of them (346 corrections, 14 confirmations); the other 17 are confirmations with no printed meq/L to check. The remaining 352 are queued for human review.
- **Fine-tuning with a held-out test set.** LoRA on Qwen3-4B (MLX), with labels from the reports' own arithmetic and a test set split by well. On 442 test values, accuracy was 0.37 with the qwen3:8b setup it replaced, 0.47 with qwen3:8b and three worked examples, and 0.68 with the fine-tuned model. On raw page text the gain is small (0.17 to 0.24), and I report it that way.
- **LLMs in a product.** A provider chain (OpenAI, then Claude, then Gemini) with timeouts, retry, JSON output and prompt caching. Every reply passes a deny-list and an unsourced-fact check before a person sends it.
- **Cost control.** A router sends background jobs to Claude, Codex, local models or a GPU VM, with a monthly USD cap and provider back-off on quota errors. 1,544 calls logged, metadata only.
- **Tests, as counted in the code (not a pass rate):** 1,200+ pytest functions in ResonAnza and Orquestra; 570+ Vitest cases in LeadBellus, about 180 of them on the AI layer; 249 pytest tests in lead-intelligence; 180 in Iara.

---

## Selected projects

**Orquestra / ResonAnza** · [resonanza.com.br](https://resonanza.com.br) · code private; architecture and a tested Horner module in [resonanza-architecture](https://github.com/prinny2/resonanza-architecture)
ResonAnza is a geoscience data platform that turns decades of public oil-exploration records into sourced groundwater data near Brazil's onshore oil fields. Orquestra is the processing system I built for it.

- **Document pipeline.** The oil regulator's (ANP) well files are PDFs (many of them scans from the 1970s to the 1990s), fixed-width sheets and digital logs. OCR and parsers turn them into structured records. A Claude extraction step (Files API, retries by error type, a cache keyed by document, prompt and model) is built and tested.
- **"Explain this result."** Retrieval is by ID, not by similarity: each question names one object (a well, a sample, a map cell), and an exact lookup returns its full evidence. Raw OCR text enters the pack labeled as untrusted data, and no number from it may appear in an answer. This reduces the risk of prompt injection through scanned documents; it does not remove it.
- **Uncertainty on every number.** Each value is labeled measured, estimated or inferred. Maps are tested with spatially blocked cross-validation, models with held-out test sets.
- **Runs unattended on a Mac.** A local LLM (qwen3:8b on Ollama) behind code guards, a deploy that tests each commit in an isolated worktree before updating itself, an encrypted daily backup and a phone panel. GitHub Actions CI with ruff, coverage and CLI smoke tests. About 97,000 lines of Python across the two repositories.
- **Stack:** Python, FastAPI, SQLAlchemy, Typer, Swift (Apple Vision), Ollama, Claude API, MLX, scikit-learn, SwiftUI, pytest

<details>
<summary><b>The geoscience results so far</b></summary>

- **Data (16/12/2026):** 52,752 documents from the ANP's well folders, about 19,900 of them read by OCR; 20,521 well-log files; 157,282 water wells from the national groundwater registry (SIAGAS); 24 onshore basins. (An earlier snapshot of 08/12/2026 listed 52,564 ANP documents covering 17,695 wells and 156,075 SIAGAS wells.)
- **Açu aquifer map, Potiguar basin:** top, base and thickness on a 1-km grid, from formation tops in 451 oil wells. Spatial cross-validation with 15-km blocks: 24 m median error on the top within about 10 km of a well, larger farther out. Against published studies the base and thickness are off by about 84 m, reported as is. The 90% intervals were calibrated and covered 88.5% of wells, and the map ranks where the next measurement would cut uncertainty most.
- **Well integrity, as a documentation gap:** in 447 wells the file records the Açu top; only 67 also document casing below that point. Cement covering the top is documented in 2. This is a gap in the public records, not evidence of contamination. (Corrected 15 Dec 2026 from an earlier figure of ~63 of ~7,600.)
- **Geothermal gradients:** bottom-hole temperatures read from 4,236 wells; 2,910 remained after quality control, giving about 26–29 °C/km in the main basins (preliminary). This replaces an old verdict that rested on 5–12 wells.
- **In progress:** a hydrochemical base built from formation-test water analyses (6,983 reports after a re-read on 22 Dec 2026).
- **Negative result, kept on the record:** salinity read from well logs does not yet beat depth alone.

</details>

<img src="assets/mapa-acu-2026-12-08.png" alt="Açu aquifer, Potiguar basin: depth to top, thickness and 90% uncertainty on a 1-km grid, with the 451 wells that have a formation top" width="100%">

*Açu aquifer on a 1-km grid: depth to top, thickness, and uncertainty of the top (labels in Portuguese).*

Research stage, pre-revenue.

**LeadBellus** · [Try the clinic reply demo (sample data)](https://prinny2.github.io/demos/clinic-replies/) · [Replay a webhook](https://prinny2.github.io/demos/webhook-replay/)
AI-written WhatsApp sales replies for aesthetic clinics, reviewed and sent by clinic staff.

- **LLM layer:** OpenAI, then Claude, then Gemini, with per-call timeouts, retry, JSON output and Anthropic prompt caching.
- **Compliance after generation:** a deny-list (guaranteed results, diagnoses, fixed prices) and a detector of unsourced facts (schedules, availability, payment terms). A failing reply gets one targeted rewrite, then safe fallback text with a warning.
- **Integrations:** Meta WhatsApp Cloud API (HMAC-verified webhooks, deduplication) and Z-API behind one provider interface; Stripe subscriptions with idempotent webhooks; Firestore rules that keep billing fields server-only.
- **Known limits:** the timeout does not cancel the losing request, retries do not back off, and the fact detector's recall on real traffic has not been measured.
- **Stack:** Next.js 16, React 19, TypeScript, Firestore, Stripe, Docker on AWS EC2 behind Caddy, GitHub Actions deploy over SSH with health check and rollback, Vitest. Ran live with Stripe billing; paused in December 2026, pre-revenue.

**Source-verified study engine** · personal project, code private
- 1,664 questions from 30 real public-service exams, most of them mapped to syllabus topics.
- A generated question must quote statute text that a checker finds word for word in the official source.
- Three independent LLM reviewers (source, hostile appeal, blind solve), then a corrector and a skeptic. One logged batch of 234: 203 approved, 27 corrected, 4 discarded.
- A study assistant with hand-written BM25 retrieval over 874 notes: the top passages go to Claude, the answer links the notes it used, and if the model fails the note extract is shown instead.
- **Stack:** Python, SQLite, JavaScript, Claude API

**Iara** · macOS voice agent, code private
- One tool registry serves Claude, Gemini, the Copilot SDK and a hand-written function-calling loop for local Ollama models.
- Writing files or running shell commands needs the user's approval.
- 180 tests.
- **Stack:** TypeScript, Node.js, Ollama

**[lead-intelligence](https://github.com/prinny2/lead-intelligence)** · public repository
- Lead qualification for solar installers: a rules engine that returns `accept`, `review` or `reject` with a list of reasons you can audit.
- The core has no external dependencies: clone and run in under a minute.
- A FastAPI service adds LLM scoring (Gemini, then Claude) and an RD Station webhook.
- 249 pytest tests.
- **Stack:** Python, FastAPI, pytest
