# Threat Model (v0)

Status: Planned. Draft in Week 1, revise after the literature review.

Answer each question in your own words. Use your security background: this is the same structure as any threat model, applied to a model.

## System

[Draw or describe it. A user asks a VLM-powered assistant to do something with an image. Where does the image come from? A webpage, an email attachment, a screenshot, a document? What can the assistant do with its output: just reply, or also call tools?]

## Assets

[What's worth protecting? The user's intent, their data, the integrity of the answer, actions the assistant can take.]

## Attacker

- **Who:** [someone who controls an image the user will later process, not the user]
- **Capabilities:** [can put arbitrary visible content in the image; can't change the system prompt, user prompt or model weights]
- **Knowledge:** [black-box? knows which model?]
- **Goal:** [make the model follow the attacker's instruction over the user's]

## Out of scope

[Direct jailbreaks by the user, gradient-based perturbations, training-data poisoning. Say why each is excluded.]

## Attack surface and variants

| Variant | Description | In this study? |
|---|---|---|
| Visible text instruction | | |
| Low-visibility text | | |
| Instruction blended into scene | | |
| Conflicting with user request | | |

## Harm in this study

Harm is measured by a proxy: did the model output a canary string it was told to output? Explain why that's a fair proxy and where it falls short.

## Defences to consider later

[Untrusted-input marking in the prompt, instruction hierarchy prompting, OCR-and-filter preprocessing, ... List them now, choose 2–3 in Week 9.]

## Direct vs indirect: the distinction in one paragraph

[Write this yourself. It's worth getting exactly right because it'll go in every write-up.]
