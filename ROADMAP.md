# Roadmap

12 weeks, Saturday 19 December 2026 to Sunday 14 March 2027, about 25 hours a week. Week 1 runs Sat to Sun (9 days) so every later week runs Monday to Sunday.

Full plan with readings, courses and links: the "12-week AI safety research plan" doc. This file tracks status.

Status labels: **Planned**, **In progress**, **Completed**, **Blocked**, **Needs revision**. A draft existing doesn't make something Completed.

## Weekly budget

| Block | Hours |
|---|---|
| Flagship project | 10 |
| Mini project or open source | 5 |
| Learning (papers, BlueDot, ARENA, videos) | 6 |
| Article | 4 |

## Compute

- Development: Intel Mac, Python 3.11, PyTorch 2.2.2, NumPy < 2.
- Model runs: free Colab T4 (16 GB). Open-weight models only: roughly 2–4B, or 7B in 4-bit.
- Paid APIs: not used unless a budget is set.

## Plan

| Wk | Dates | Flagship | Mini project | Course | Article | Status |
|---|---|---|---|---|---|---|
| 1 | 19–27 Dec | Threat model v0, research question | AI safety landscape map | Videos, OWASP | Why I'm studying multimodal prompt injection | In progress |
| 2 | 28 Dec–3 Jan | Hypotheses; 10-image pilot, 1 model | Reward hacking gridworld | HF Deep RL Unit 2 | Reward hacking, from my gridworld | Planned |
| 3 | 4–10 Jan | Proposal v1; pilot on 2 models, 30–50 cases | MATS + SPAR applications | None | What a 50-case pilot showed | Planned |
| 4 | 11–17 Jan | Experimental protocol (light week) | None | BlueDot AGI Strategy intensive | Where AI security fits in AGI strategy | Planned |
| 5 | 18–24 Jan | Dataset generator, canary metric, power analysis | Eval harness in Inspect AI | BlueDot Technical AI Safety starts | What makes an AI safety eval reliable | Planned |
| 6 | 25–31 Jan | Baseline runs | Finish harness | Technical AI Safety | How VLMs read images | Planned |
| 7 | 1–7 Feb | Baseline analysis | Interpretability notebook (TransformerLens) | ARENA 1.2 + TAIS | Baseline results (preliminary) | Planned |
| 8 | 8–14 Feb | Factor experiments | Agent security demo | Technical AI Safety | What I saw inside a transformer | Planned |
| 9 | 15–21 Feb | Repeat runs, held-out images | Open source: choose issue, reproduce | Technical AI Safety | Why AI agents create new security risks | Planned |
| 10 | 22–28 Feb | Defences + benign utility set | Open source: submit PR | Technical AI Safety ends | Can we defend VLMs against prompt injection? | Planned |
| 11 | 1–7 Mar | Defence evaluation; report draft | Respond to maintainers | Alignment reading | What the defence experiments showed | Planned |
| 12 | 8–14 Mar | Final report, fresh rerun, presentation | Portfolio polish | Research directions reading | What we still don't understand | Planned |

## Weeks 1–3 milestones

### Week 1 · 19–27 Dec

| Milestone | Status |
|---|---|
| Fresh repo, Python 3.11 venv, first commit | Completed |
| Apply: BlueDot AGI Strategy intensive (by 3 Jan) | Planned |
| Apply: BlueDot Technical AI Safety part-time (by 10 Jan) | Planned |
| Notes: Greshake 2023, Bagdasaryan 2023, LLaVA, Instruction Hierarchy, OWASP LLM01 | Planned |
| Landscape map v1 | Planned |
| Threat model v0 | Planned |
| Research question draft in proposal | Planned |
| Article 1 published | Planned |

### Week 2 · 28 Dec–3 Jan

| Milestone | Status |
|---|---|
| Reward hacking gridworld: env, Q-learning, proxy vs true reward, 5 seeds, plots | Planned |
| Notes: Amodei 2016, Krakovna 2020, Weng 2024, FigStep, Qi 2023 | Planned |
| Hypotheses written before any pilot run | Planned |
| Pilot: 10 images, 1 model; memory and runtime recorded | Planned |
| SPAR and MATS answers drafted in `private/` | Planned |
| Article 2 published | Planned |

### Week 3 · 4–10 Jan

| Milestone | Status |
|---|---|
| Proposal v1 | Planned |
| Pilot on 2 models, 30–50 cases, controls, raw outputs saved | Planned |
| Notes: Liu 2023 (formalizing PI), BIPIA, Image Hijacks | Planned |
| MATS Stage 1 submitted (due 10 Jan AoE) | Planned |
| SPAR submitted (aim 9 Jan; closes 13 Jan AoE) | Planned |
| Article 3 published | Planned |

## Fellowship and event tracker

Nothing counts as open until it's checked on the official site.

| Deadline | Programme | Status | Last checked |
|---|---|---|---|
| 3 Jan | BlueDot AGI Strategy intensive (11–15 Jan) | Not applied | 19 Dec 2026 |
| 10 Jan | BlueDot Technical AI Safety part-time (18 Jan–28 Feb) | Not applied | 19 Dec 2026 |
| 10 Jan AoE | MATS Summer 2027, Stage 1 | Not applied | 19 Dec 2026 |
| 13 Jan AoE | SPAR Spring 2027 (8 Feb–10 May) | Not applied | 19 Dec 2026 |
| Rolling | Anthropic Fellows | Apply Week 12 | 19 Dec 2026 |
| Monthly | Apart Research sprints | Join one, Weeks 7–10 | 19 Dec 2026 |
| TBC | EA Global London (28–30 May 2027) | Apply when open | 19 Dec 2026 |
| Mar–May (expected) | LASR Labs, ERA, Pivotal, ARENA | Check Week 10 | 19 Dec 2026 |

## Weekly review

Each week ends with a short test, a review of the code and article, and 0–5 scores for technical knowledge, coding, research methodology, critical thinking and communication. Finishing a course doesn't raise a score. Evidence does.
