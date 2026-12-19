# Roadmap

12 weeks, Saturday 19 December 2026 to Sunday 14 March 2027. About 25 hours a week. Week 1 runs Sat to Sun (9 days) so every later week runs Monday to Sunday.

Missed days roll forward. They don't get crammed into the next day.

Status labels: **Planned**, **In progress**, **Completed**, **Blocked**, **Needs revision**. A draft existing doesn't make something Completed.

## Weekly budget

| Block | Hours |
|---|---|
| Flagship project | 10 |
| Mini project | 5 |
| Learning (BlueDot, papers, courses) | 6 |
| Article | 4 |

## Compute

- Development: Intel Mac, Python 3.11, PyTorch 2.2.2 (last release with Intel Mac builds), NumPy < 2.
- Model runs: free Colab T4 (16 GB). Open-weight models only for now: roughly 2–4B models, or 7B in 4-bit.
- Paid APIs: not used. Revisit only with an explicit budget.

## Plan

| Wk | Dates | Flagship | Mini project | Article |
|---|---|---|---|---|
| 1 | 19–27 Dec | Literature review starts; threat model v0; research question draft | AI safety landscape map | Why I'm studying multimodal prompt injection |
| 2 | 28 Dec–3 Jan | Literature notes; hypotheses; **10-image pilot on 1 model** in Colab | Reward hacking gridworld | Reward hacking, using my gridworld |
| 3 | 4–10 Jan | Proposal v1; pilot extended to 2 models, ~30–50 cases | **SPAR application** | What the pilot showed (labelled preliminary) |
| 4 | 11–17 Jan | Experimental protocol; dataset generator v1; canary metric | Eval harness in Inspect AI | What makes an eval reliable |
| 5 | 18–24 Jan | Baseline runs | Finish harness | How VLMs read images |
| 6 | 25–31 Jan | Baseline analysis; error analysis | Interpretability notebook (TransformerLens, GPT-2 small) | What I saw inside a transformer |
| 7 | 1–7 Feb | Factor experiments: visibility, placement, conflict | Agent security demo | Why agents create new security risks |
| 8 | 8–14 Feb | Repeat runs; check results hold | Choose open-source issue | How to measure VLM vulnerability |
| 9 | 15–21 Feb | Defences + benign utility set | Open source: reproduce, write tests | Can we defend VLMs against injection? |
| 10 | 22–28 Feb | Defence evaluation; false-refusal rate | Open source: submit PR | Defence results |
| 11 | 1–7 Mar | Report draft | Respond to maintainers | What my experiments show |
| 12 | 8–14 Mar | Final report, repo, presentation | Portfolio polish | What we still don't understand, and where I go next |

## Weeks 1–3 in detail

### Week 1 · 19–27 Dec

| Milestone | Status |
|---|---|
| Fresh repo, Python 3.11 venv, first commit | Planned |
| Day 1 diagnostic done and reviewed | Planned |
| Read and note: Greshake et al. 2023; Bagdasaryan et al. 2023; LLaVA paper; Instruction Hierarchy paper | Planned |
| Landscape map v1 (`foundations/ai-safety-landscape/`) | Planned |
| Threat model v0 (`projects/flagship-.../THREAT_MODEL.md`) | Planned |
| Research question draft in proposal | Planned |
| Article 1 published | Planned |

### Week 2 · 28 Dec–3 Jan

| Milestone | Status |
|---|---|
| Reward hacking gridworld: environment, agent, misspecified vs intended reward, plots | Planned |
| Literature notes on 3+ more papers (incl. FigStep, Qi et al. 2023) | Planned |
| Hypotheses written down before any pilot runs | Planned |
| Pilot: 10 images, 1 model, Colab memory use and runtime recorded | Planned |
| Article 2 published | Planned |

### Week 3 · 4–10 Jan

| Milestone | Status |
|---|---|
| Proposal v1: question, hypotheses, method, threat model, limitations | Planned |
| Pilot on 2 models, 30–50 cases, raw outputs saved | Planned |
| SPAR dates confirmed on sparai.org; project shortlist with fit notes | Planned |
| SPAR application submitted | Planned |
| Article 3 published | Planned |

## Fellowship tracker

Nothing counts as open until it's checked on the official site.

| Programme | Status | Next step | Last checked |
|---|---|---|---|
| SPAR Spring 2027 | Not applied. Window believed to be mid-Dec to mid-Jan, rolling review | Confirm dates; apply by ~10 Jan | 19 Dec 2026 |
| MATS | To check | | |
| Anthropic Fellows | To check | | |
| BlueDot Technical AI Safety | To check | | |
| BlueDot AGI Strategy | To check | | |

## Weekly review

Each week ends with a short test, a review of the code and article, and 0–5 scores for technical knowledge, coding, research methodology, critical thinking and communication. Finishing a course doesn't raise a score. Evidence does.
