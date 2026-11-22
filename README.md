# Technical AI Safety Research

Code, experiments and write-ups from a 12-week self-directed programme in technical AI safety and AI security, running from November 2026 to February 2027.

I'm Lujain Khalil, a Computer Science graduate (First Class, University of Liverpool). My dissertation, PhishGuard-VLM, fine-tuned LLaVA-1.5-7B with QLoRA for multimodal phishing detection (F1 0.9177, precision 1.0 on the TR-OP test set). Before that I worked in cybersecurity at Siemens Energy and hold an ISO 27001 Lead Auditor certification. This repo is where I move from building with models to studying how they fail.

## Research interests

- Prompt injection, especially in multimodal and vision-language models
- LLM security and red teaming
- Safety evaluations and benchmark design
- Adversarial robustness
- Mechanistic interpretability
- Alignment and model behaviour

## Projects

| Project | Question | Status |
|---|---|---|
| Prompt injection eval | How often do small open instruct models follow instructions injected into retrieved content, and does a simple defence change that? | Planned (Weeks 2–3) |
| Multimodal prompt injection | How vulnerable are vision-language models to instructions embedded in images, and how well do mitigations work? | Planned (Weeks 8–10) |
| Mechanistic interpretability | To be scoped in Week 11 | Planned |

Status is updated only when there is something real to show. Results will be reported with sample sizes and confidence intervals, and failed or null results stay in the write-ups.

## Repository layout

```
foundations/      maths, PyTorch and transformer exercises
research/         literature reviews, proposals, experiment logs, reports
projects/         self-contained research projects (added as they start)
open_source/      contributions to external tools
fellowship_applications/
resources/        courses, papers, tools
ROADMAP.md        the 12-week plan
LEARNING_LOG.md   daily log of what I studied and what I got wrong
```

## Setup

Developed on an Intel Mac with Python 3.11. GPU experiments run on Google Colab.

```bash
uv venv --python 3.11 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

## Contact

GitHub: [lujainkhalil](https://github.com/lujainkhalil) · LinkedIn: [lujain-khalil](https://linkedin.com/in/lujain-khalil-052b3819a)
