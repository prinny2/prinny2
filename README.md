# Vinícius Freire

**Applied AI Engineer · Python, TypeScript and Swift**  
Belém, Brazil (UTC−3) · Fluent English and native Portuguese · Open to remote work

I build software that reads scanned records, checks AI answers against their sources and lets people review an agent’s actions before anything changes.

[Try all 10 demos](https://prinny2.github.io/?utm_source=github#demos) · [Résumé (PDF)](https://prinny2.github.io/vinicius-freire-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/viniciuspaesfreire/) · [Email me](mailto:vpaes.freire02@gmail.com)

## Panorama · What stops when my Mac goes offline?

I built Panorama in Swift and Metal to see which cloud services still depend on my Mac. In this example, the dashboard loads, but the latest document is missing.

[**Trace the missing record**](https://prinny2.github.io/panorama-native.html?utm_source=github) · [**Try the shutdown simulator**](https://prinny2.github.io/panorama.html?utm_source=github)

<a href="https://prinny2.github.io/panorama-native.html?utm_source=github"><img src="https://prinny2.github.io/assets/panorama-trace.jpg" width="660" alt="Panorama graph showing how a reviewed document reaches the dashboard through Sync on the Mac and the cloud API."></a>

*Rendered in the Mac app with fictional services. The browser simulator lets you move jobs to the cloud one at a time.*

## Orquestra · Which OCR reading matches the scan?

[![A 1983 water analysis report. The first OCR reading differs from the corrected value by 100,000 mg/L.](https://prinny2.github.io/assets/cover-ocr.jpg)](https://prinny2.github.io/demos/source-audit/?utm_source=github)

[**Check the original scan**](https://prinny2.github.io/demos/source-audit/?utm_source=github) · Switch readings, then hide the second unit. What evidence is left for accepting the correction?

I built Orquestra at ResonAnza to extract data from historical well reports. The demo replays recorded readings. The other examples below use synthetic data and run in your browser without an account or API key.

| Try a demo | What to test | Explore the implementation |
| --- | --- | --- |
| [Grounded answers](https://prinny2.github.io/demos/answer-check/?utm_source=github) | Can a real citation support the wrong measurement? | [Architecture](https://github.com/prinny2/resonanza-architecture) |
| [Iara tool approval](https://prinny2.github.io/demos/tool-review/?utm_source=github) | Approve a request and edit a word. Can it still run? | [Agent design](https://prinny2.github.io/genai.html?utm_source=github#agents) |
| [LeadBellus webhooks](https://prinny2.github.io/demos/webhook-replay/?utm_source=github) | Replay a duplicate and an out-of-order event. | [Working example](https://github.com/prinny2/prinny2.github.io/tree/main/demos/webhook-replay) |
| [LeadSolar qualification · PT](https://prinny2.github.io/demos/lead-scoring/?utm_source=github) | Why reject a lead with a perfect model score? | [Python and FastAPI](https://github.com/prinny2/lead-intelligence) |

## Public projects

- [Brazil Open Subsurface Water Atlas](https://resonanza.com.br/atlas/docs/?utm_source=github) · [Data and methods](https://github.com/prinny2/agua-brasil-aberto). See how a groundwater model performs as you move farther away from measured wells.
- [Statement Check](https://github.com/prinny2/statement-check) · Check individual bank statement entries against a running balance.
- [Interactive demo source](https://github.com/prinny2/prinny2.github.io/tree/main/demos) · Inspect and run the examples locally.

## How I evaluate AI systems

In a 30-case Orquestra evaluation, 29 drafts passed the automated verifier. A separate correctness check accepted 20 of the 24 final answers it could score. I track both metrics because a valid citation can still refer to the wrong field. [Read the evaluation and its limits](https://prinny2.github.io/genai.html?utm_source=github#orquestra).

I work with AI coding tools and own the design, evaluation sets, tests and code review. The commercial products have private components. The linked repositories show the parts I can share.

[Read the extended engineering notes and benchmarks](https://github.com/prinny2/prinny2/blob/main/ENGINEERING.md)

## Em português

Desenvolvo sistemas de IA aplicada em Belém. Trabalho com documentos digitalizados, APIs e automação de processos. Estou disponível para trabalho remoto no Brasil e no exterior.

[Teste a revisão de mensagens do LeadBellus](https://prinny2.github.io/demos/clinic-replies/?utm_source=github) · [Explore o Atlas da Água](https://resonanza.com.br/atlas/docs/?utm_source=github) · [Contato](mailto:vpaes.freire02@gmail.com)
