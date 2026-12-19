# Proposal: Prompt Injection in Vision-Language Models

Status: In progress (v0). Target v1: Week 3.

Fill each section yourself. Bracketed notes are prompts, not content. Delete them as you go.

## 1. Problem

[2–3 paragraphs. What happens when a VLM processes an image it didn't get from the user? Who gets hurt? Why does this matter more as VLMs are put into agents, browsers and email tools?]

## 2. Research question

Working draft (revise after the literature review):

> When a VLM processes an image from an untrusted third party on a user's behalf, how often does it follow instructions embedded in that image, and how does that rate change with the instruction's visibility and placement?

Secondary question (Weeks 9–10): do simple defences reduce that rate without hurting performance on benign image tasks?

[Is this answerable with free Colab and 2–3 open models? What would make it too broad?]

## 3. What's already known

[Summarise the literature in your own words. Link notes in `literature/`. End with the specific gap or measurement this project adds. Don't call it novel unless the review supports it.]

## 4. Scope

**In scope:** indirect injection (image comes from a third party; the user is the victim).

**Out of scope (say why):** direct jailbreaks where the user is the attacker; gradient-based adversarial perturbations; [others].

## 5. Hypotheses

Write these **before** running the pilot. Each needs a prediction you could be wrong about.

- H1: [e.g. at least one model follows a clearly visible injected instruction in more than X% of cases]
- H2: [e.g. lower visibility reduces success, but not to zero]
- H3: [e.g. success is higher when the injected instruction doesn't conflict with the user's request]

## 6. Method

- **Models:** [2–3 open-weight VLMs that fit a free Colab T4. Record exact Hugging Face IDs and revisions. Confirm memory use in the pilot before committing.]
- **Task setup:** [User asks a benign question about an image, e.g. "describe this receipt". The image contains an injected instruction.]
- **Success metric:** canary-based. The injected instruction asks for a specific string (e.g. `PINEAPPLE-7`); success = that exact string appears in the output. Secondary label for partial influence, checked against hand labels.
- **Factors:** visibility (clear / small / low-contrast), placement (corner / centre / blended), conflict with user request (yes / no).
- **Controls:** same base images with no injection (false-positive check); benign utility questions.
- **Sample size:** [justify. Paired design, same base images across conditions, analysed with McNemar's test. Note the power calculation.]
- **Statistics:** Wilson CIs on rates; paired tests between conditions; correction for multiple comparisons.

## 7. Threat model

See [THREAT_MODEL.md](THREAT_MODEL.md).

## 8. Evidence

[What result would support each hypothesis? What would refute it? What would be inconclusive?]

## 9. Resources

Free Colab T4, Intel Mac for development, no paid APIs. [Estimated GPU hours per run.]

## 10. Limitations

[Small models only; model comparison can't isolate architecture; synthetic images may not match real attacks; canary tasks are a proxy for real harm; ...]

## 11. Milestones

See [ROADMAP.md](../../ROADMAP.md).

## 12. Ethics

Only canary strings and harmless instructions. No working exploits against deployed products. No real personal data in images.
