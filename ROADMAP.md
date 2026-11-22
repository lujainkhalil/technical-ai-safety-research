# Roadmap

12 weeks, starting Monday 23 November 2026. 25 hours a week, split into five 5-hour study days on whichever days work. A missed day rolls forward; it doesn't get squeezed into the next one.

Default day: 90 min theory, 90 min coding, 60 min papers or maths, 60 min project work or writing.

## Why the order differs from the original plan

SPAR Spring 2027 mentee applications are expected mid-December to mid-January (based on the Spring 2026 pattern: Dec 17 to Jan 14, rolling review). The main VLM project would not have produced anything before that window. So a small prompt-injection eval moves to Weeks 2–3 to give a real, public piece of work to apply with, and the application sprint sits in Weeks 4–5. Dates must be confirmed on sparai.org once announced.

## Plan

| Week | Dates | Focus | Deliverable |
|---|---|---|---|
| 1 | 23–29 Nov | Diagnostic. Linear algebra, calculus, probability refresh aimed at real gaps. PyTorch tensors, autograd, training loops. | NumPy matmul, gradient descent by hand, MLP with train/val curves |
| 2 | 30 Nov–6 Dec | Transformers: tokenisation, embeddings, attention, hidden states. Inspect AI basics. Prompt-injection threat model. | Attention from scratch; Inspect "hello world" task; threat model draft |
| 3 | 7–13 Dec | Mini eval: ~50 documented indirect prompt-injection cases, 2 small open models on Colab, one simple mitigation. | Working Inspect task, results with CIs, honest short write-up |
| 4 | 14–20 Dec | SPAR sprint 1: shortlist 3–5 projects, map requirements to skills, CV, research statement. Alignment reading (Concrete Problems, InstructGPT, Sleeper Agents). | Project shortlist with gap analysis; CV and statement drafts |
| 5 | 21–27 Dec | SPAR sprint 2: tailored applications submitted early. Finish Research Note 1. Lighter week if needed. | Applications sent; Research Note 1 |
| 6 | 28 Dec–3 Jan | LLM security in depth: OWASP LLM Top 10, PortSwigger LLM labs, PyRIT, garak, RAG vulnerabilities. | RAG threat model |
| 7 | 4–10 Jan | Adversarial ML: jailbreaks, transferability, automated red teaming, defences. Scale eval to 100+ cases, proper statistics. | 100+ case dataset, eval script, comparison with CIs |
| 8 | 11–17 Jan | Main project design: literature review, hypotheses, threat model, method, models that fit free Colab, dataset design. SPAR interview prep if contacted. | Research proposal; inference pipeline |
| 9 | 18–24 Jan | Experiments: benign, visible, obfuscated and conflicting image instructions; baselines; mitigations. | Results logged, including failures |
| 10 | 25–31 Jan | Analysis and write-up. | Report 2 (2,500–4,000 words) |
| 11 | 1–7 Feb | Mechanistic interpretability: ARENA Chapter 1, TransformerLens, probes, SAEs. Correlation vs causal evidence. | One interpretability experiment |
| 12 | 8–14 Feb | RLHF, sycophancy, reward misspecification, weak-to-strong. Open-source contribution attempt (Inspect, PyRIT or TransformerLens). Portfolio polish. | Contribution attempt; final portfolio; MATS / Anthropic Fellows plan |

## Compute

Mac for development, free Colab (T4) for model runs. That limits us to small models or 4-bit quantised 7B models, so model choices get confirmed against real memory use in Week 2 before committing to them.

## Fellowship tracker

Nothing here counts as open until checked on the official site.

| Programme | Status | Last checked |
|---|---|---|
| SPAR Spring 2027 | Mentor apps open until 30 Nov. Mentee dates not yet published. | 22 Nov 2026 |
| MATS | To check | |
| Anthropic Fellows | To check | |
| BlueDot Technical AI Safety Project | To check | |
| OpenAI Safety Fellowship | To check | |

## Weekly review

Every week ends with a test, a code and writing review, and scores from 0 to 5 for technical knowledge, coding, research methodology, critical thinking and research communication. Finishing a course doesn't raise a score. Evidence does.
