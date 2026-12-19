# Learning Log

One entry per study day. Short and honest. The "got wrong" line matters most.

```
### YYYY-MM-DD · Day N · Xh
Did:
Understood (in my own words):
Got wrong / still confused:
Papers:
Commits:
Next:
```

## Weekly summary template

```
## Week N · dates
Own hours: X / 15 (courses: Xh, not counted)
Flagship:
Mini project:
Article: (link)
Papers read:
Blocked:
Scores (0–5): knowledge _ · coding _ · methodology _ · critical thinking _ · communication _
This week's area: enjoyment _ / 5 · aptitude _ / 5 (judged by output)
Evidence for scores:
Change for next week:
```

---

## Week 1 · 19–27 Dec 2026

Own hours: 1.5 / 15

### 2026-12-19 · Day 1 · 1.5h
Did: Google DeepMind AGI Safety Short Course (75 min). Joined the AISafety.com reading group on Discord (next meeting 24 Dec).
Understood (in my own words):
- New to me: hidden misalignment. Draft definition: the model acts in a competent, goal-driven way but isn't fully aligned with what we expect. (Needs the "hidden" half: why our checks don't catch it.)
- Doubt: a model's reasoning trace in training may not be truthful if it knows the trace is being evaluated. Still to separate: unfaithful with no intent (post-hoc rationalisation) vs deliberately hidden because monitored. Still to add: what experiment would settle it.
- Detection families and their weakness against a hiding model:
  - Testing behaviour: the model may know it's being tested and act aligned. Also, tests only cover situations I think of.
  - Reading the reasoning: the trace may not reflect what the model is doing.
  - Looking inside the model: not sure yet. Open: if I found a "deception" direction, how would I know it tracks deception and not a correlate?
  - Designing deployment so it stays safe anyway (control): limits harm without detecting anything. Open: what it depends on, and what happens when the model gets more capable than its monitor.
- Question (v1): how to prevent evaluation awareness from impacting testing behaviour in misaligned models.
  - To revise: drop "in misaligned models" (we don't know which ones are), and pick one of: the model noticing it's tested, or the model changing behaviour because it noticed.
Got wrong / still confused: definition of hidden misalignment also describes open misalignment; merged two kinds of unfaithful reasoning; no answer yet for interpretability's weakness.
Scores: new idea 2.5/5 · doubt 3/5 · detection families 4, 3, 0, 2 /5 · question 3.5/5
Papers: none yet. Optional, to track: Turpin et al. (2023), Language Models Don't Always Say What They Think; Baker et al. (2025), Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation (details unverified).
Flagship note: synthetic injected images may look like tests to a model, so measured attack rates may not match real use. Goes in the brief's limitations.
Commits: this log entry
Next: Ngo, Chan and Mindermann, with the five questions. Revise the question wording.
