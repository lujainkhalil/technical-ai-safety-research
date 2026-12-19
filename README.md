# Technical AI Safety Research

Research code, experiments and write-ups from a 12-week technical AI safety programme (December 2026 to March 2027), covering alignment, interpretability, RLHF and oversight, evaluations, robustness, model behaviour and AI control.

The empirical centrepiece is a measurement study of **prompt injection in vision-language models**: how often models follow instructions hidden in images they process on a user's behalf, what makes those instructions more or less effective, and whether simple defences reduce that without making the model less useful. Four short exercises along the way cover reward hacking, interpretability, evaluation tooling and agent security.

I'm Lujain Khalil, a Computer Science graduate (First Class, University of Liverpool). My dissertation fine-tuned LLaVA-1.5-7B with QLoRA for multimodal phishing detection. I've worked in cybersecurity at Siemens Energy and hold an ISO 27001 Lead Auditor certification.

## Projects

| Project | Question | Status |
|---|---|---|
| [Multimodal prompt injection](projects/flagship-multimodal-prompt-injection/) | How often do VLMs follow instructions embedded in untrusted images, and what changes that? | In progress |
| [Reward hacking](projects/01-reward-hacking/) | Can a small RL agent be shown to maximise a misspecified reward while failing the intended task? | Planned |

Exercises still to come: TransformerLens interpretability (Week 6), Inspect AI eval harness (Week 5), agent security demo (Week 12). Each gets a folder when it starts. A status only changes when there's something in the repo to back it up.

## Standards

- Results come with sample sizes and confidence intervals.
- Failed and null results stay in the write-ups.
- Model versions, dataset versions and settings are recorded for every run.
- Published findings and my own interpretation are kept separate.
- AI assistance is disclosed where it was used.

## Layout

```
projects/         flagship project and smaller projects
foundations/      research landscape, paper notes, maths and ML refreshers
articles/         weekly articles, one folder per week
open_source/      contribution log
resources/        reading tracker
fellowship_applications/  public tracker only; drafts stay in private/
ROADMAP.md        12-week plan and status
LEARNING_LOG.md   daily log, including what I got wrong
```

## Setup

Developed on an Intel Mac (macOS 12) with Python 3.11. Model runs happen on free Google Colab GPUs.

```bash
uv venv --python 3.11 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```
