# Roadmap

12 weeks, Saturday 19 December 2026 to Sunday 14 March 2027. Week 1 runs Sat to Sun (9 days) so every later week runs Monday to Sunday.

Full plan, with readings, article briefs and the application-readiness track: the "AI safety 12-week plan, revised (15h a week)" doc. This file tracks status.

Status labels: **Planned**, **In progress**, **Completed**, **Blocked**, **Needs revision**. A draft existing doesn't make something Completed.

## Workload

- **15 hours a week of my own work** by default. 10 in a busy week, up to 20 in an intensive one.
- **Courses don't count towards those hours.** BlueDot adds about 5h a week in Weeks 2 to 10, and about 10h in Weeks 5 and 6 when both courses overlap. Self-study materials add up to about 2h a week.

| Block (own work, 12 weeks) | Hours |
|---|---|
| Flagship project | 55 |
| Articles (12 at about 4h) | 48 |
| Reading outside courses | 40 |
| Exercises | 13 |
| Open source | 12 |
| Admin, applications, community | 12 |
| **Total** | **180** |

**10-hour week:** a 600-word article, plus the one flagship task or exercise that's mid-run. Drop extra reading and open source.

## Compute

- Development: Intel Mac (x86_64), macOS 12.7.6, Python 3.11, PyTorch 2.2.2, NumPy < 2. No local GPU.
- Model runs: free Colab (not yet tested; checked in Week 3). Open-weight models only. No paid APIs unless a budget is set.

## Plan

| Wk | Dates | Theme | Course (extra) | Flagship | Exercise / open source | Article | Status |
|---|---|---|---|---|---|---|---|
| 1 | 19–27 Dec | What AI safety is and why it's hard | None | One-page project brief | None | Which premise of the AI risk case is weakest? | In progress |
| 2 | 28 Dec–3 Jan | Outer alignment: specification gaming, reward hacking | AGI Strategy | First paper: Greshake et al. | Ex 1: reward hacking gridworld | What my gridworld agent taught me | Planned |
| 3 | 4–10 Jan | Inner alignment: goal misgeneralisation, learned optimisation, instrumental convergence | AGI Strategy | Literature, threat model, Colab check | None | Reward hacking vs goal misgeneralisation | Planned |
| 4 | 11–17 Jan | Transformers and modern language models | AGI Strategy | Hypotheses; pilot, 10 images, 1 model | None | What a transformer actually computes | Planned |
| 5 | 18–24 Jan | Interpretability I: circuits, features, superposition | AGI Strategy + Technical AI Safety | Protocol frozen; Inspect harness | Ex 3: Inspect AI eval (the harness) | Review: Toy Models of Superposition | Planned |
| 6 | 25–31 Jan | Interpretability II: causal interventions and limits | AGI Strategy + Technical AI Safety | Dataset generator v1 | Ex 2: TransformerLens | Can we trust interpretability results? | Planned |
| 7 | 1–7 Feb | RLHF, reward models, preference learning | Technical AI Safety | Baseline runs, 2 models | None | What RLHF fixes and what it can't | Planned |
| 8 | 8–14 Feb | Scalable oversight | Technical AI Safety | Baseline analysis | Open source: survey and choose | Debate vs weak-to-strong | Planned |
| 9 | 15–21 Feb | Evaluations: design, validity, contamination | Technical AI Safety | Factor experiment, held-out set | Open source: reproduce | When is an eval valid? | Planned |
| 10 | 22–28 Feb | Adversarial robustness, jailbreaks, multimodal | Technical AI Safety ends | One defence, utility, false refusals | Open source: implement | Why robustness is still unsolved | Planned |
| 11 | 1–7 Mar | Deceptive alignment and model behaviour | None | Report draft, repeat runs | Open source: submit PR | What model organisms of misalignment show | Planned |
| 12 | 8–14 Mar | AI control, agents, synthesis | None | Final report, rerun from scratch | Ex 4: agent security demo; respond to review | Control vs alignment, and where I want to work | Planned |

## Weeks 1–3 milestones

### Week 1 · 19–27 Dec

| Milestone | Status |
|---|---|
| Fresh repo, Python 3.11 venv, first commit | Completed |
| Apply: BlueDot AGI Strategy part-time, 28 Dec–31 Jan (deadline 20 Dec) | Planned |
| Apply: BlueDot Technical AI Safety part-time, 18 Jan–28 Feb (deadline 10 Jan) | Planned |
| DeepMind AGI Safety Short Course (75 min) | Planned |
| Notes: Ngo, Chan & Mindermann; Grace (2022) | Planned |
| One-page flagship brief | Planned |
| `private/evidence-log.md` started | Planned |
| Article 1 published | Planned |

### Week 2 · 28 Dec–3 Jan

| Milestone | Status |
|---|---|
| Exercise 1: gridworld, own Q-learning, proxy vs true reward, 5 seeds, plots | Planned |
| Notes: Krakovna et al. (2020), Skalse et al. (2022), Greshake et al. (2023) | Planned |
| Article 2 published | Planned |

### Week 3 · 4–10 Jan

| Milestone | Status |
|---|---|
| Notes: Shah et al. (2022), Hubinger et al. (2019), Bagdasaryan et al. (2023) | Planned |
| Threat model v0 | Planned |
| Free Colab GPU runtime confirmed working | Planned |
| Project description v0 (150 words) | Planned |
| SPAR application (only if a listed project fits; closes 13 Jan AoE) | Planned |
| Article 3 published | Planned |

## Exercises

| # | Week | Exercise | Deliverable | Status |
|---|---|---|---|---|
| 1 | 2 | Reward hacking gridworld | Notebook, proxy vs true return plot, 300-word note | Planned |
| 2 | 6 | TransformerLens: induction heads + one activation patching experiment | Notebook, 300-word note | Planned |
| 3 | 5 | Inspect AI eval (becomes the flagship harness) | Harness with README and a test | Planned |
| 4 | 12 | Agent security demo: injected file, unwanted tool calls, one permission boundary | Notebook with before/after rates | Planned |

Open source: Weeks 8–12, first choice `UKGovernmentBEIS/inspect_evals`. Log in `open_source/contribution-log.md`.

## Application milestones

| When | Check |
|---|---|
| Week 4 · 17 Jan | Articles 1–4, gridworld, threat model, pilot outputs, CV v1 |
| Week 8 · 14 Feb | Dated protocol commit, harness with test, baseline with intervals, TransformerLens notebook, 8 articles, one piece of external feedback |
| Week 12 · 14 Mar | Report reproduces from scratch, 12 articles, PR submitted, portfolio README, research statement, research question shortlist |
| Months 4–6 | Flagship extension, second-direction mini-project, applications to LASR, ERA, Pivotal, MARS, SPAR Fall |

## Fellowship and course tracker

"Confirmed" means checked on the official page. Estimates need checking in Week 10.

| Deadline | Opportunity | Status | Checked |
|---|---|---|---|
| 20 Dec | BlueDot AGI Strategy part-time (28 Dec–31 Jan) | Confirmed; not applied | 19 Dec 2026 |
| 10 Jan | BlueDot Technical AI Safety part-time (18 Jan–28 Feb) | Confirmed; not applied | 19 Dec 2026 |
| 10 Jan AoE | MATS Summer 2027, Stage 1 | Skipping this round (official pages conflict on status) | 19 Dec 2026 |
| 13 Jan AoE | SPAR Spring 2027 (8 Feb–10 May) | Confirmed; only if a project fits | 19 Dec 2026 |
| Rolling | Anthropic Fellows | Needs US/UK/Canada work authorisation; no visa sponsorship | 19 Dec 2026 |
| Monthly | Apart Research sprints | Join one in a 20-hour week | 19 Dec 2026 |
| Late Mar (est.) | LASR Labs summer | Estimated from 2026 | 19 Dec 2026 |
| Apr (est.) | ERA Cambridge summer | Estimated from 2026 | 19 Dec 2026 |
| May (est.) | Pivotal, MARS | Estimated from 2026 | 19 Dec 2026 |

## Weekly review

Each week ends with a short test, a review of the code and article, and 0–5 scores for technical knowledge, coding, research methodology, critical thinking and communication. Also log enjoyment and aptitude (1–5) for the week's area; these pick the second research direction in Week 12. Finishing a course doesn't raise a score. Evidence does.
