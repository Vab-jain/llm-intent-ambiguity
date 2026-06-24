# Investigating Internal LLM Representations Under Intent Ambiguity

> **Status:** Early-stage research, work in progress.

## What This Is About

LLMs silently resolve ambiguity. When a user instruction is underspecified, the model picks one interpretation based on its training prior and commits to it, without flagging that a choice was made. The output looks equally confident whether the model had one obvious path forward or was choosing between several valid but conflicting interpretations.

**Research question:** Do the internal representations of an LLM look different when the model is resolving an ambiguity about user intent vs. executing an unambiguous instruction? If so, can we detect that difference reliably?

This is a question about representation geometry under pragmatic uncertainty, not about any particular detection method.

## Scoping: Pragmatic Specification Gaps (PSGs)

To keep this tractable, we define a specific form of ambiguity called a **Pragmatic Specification Gap (PSG)**: the user instruction omits a decision-relevant parameter, multiple valid interpretations exist, and the model silently commits to one.

Out of scope:
- Factual uncertainty or hallucination
- Linguistic ambiguity (word sense disambiguation, etc.)
- Vague or poorly formed instructions
- Output-level confidence calibration

The focus is on cases where the model produces a technically valid output that silently violates the user's implicit intent.

### Example

> **Instruction:** "Implement the loss function for Bootstrapped DQN per Osband et al. 2016."
>
> The original paper uses a vanilla Bellman error, but the LLM generates a Double DQN loss because Double DQN dominates in training data. The code compiles, passes tests, but implements the wrong thing. The model made a consequential assumption without surfacing it.

## Research Direction

The hypothesis is that when a model hits a PSG (the user's specific context conflicts with the model's training prior), this conflict should leave a trace in intermediate representations, even if the final output distribution collapses to a single confident answer.

One candidate approach is lightweight probing on hidden states combined with contrastive decoding for clarification. But the detection mechanism is a replaceable module. The scientific question is whether and how the representation space encodes intent ambiguity, not which classifier you bolt on top.

Directions being explored:
- **Representation analysis:** What do hidden states look like under PSG vs. non-PSG conditions?
- **Lightweight probing:** External classifiers on frozen model representations
- **Contrastive decoding:** Sampling diverse continuations and clustering by semantic equivalence to find axes of ambiguity
- **Dataset construction:** A labeled corpus of PSG instances with associated internal representations

The direction may pivot based on initial results. The methodology serves the question, not the other way around.

## Concept Note

[Research Concept Note (PDF)](research_concept_note.pdf): motivation, problem definition, proposed approach, and open questions.

## Roadmap

- [x] Problem formulation and scoping
- [x] Literature positioning
- [ ] Preliminary probing experiments
- [ ] Baseline comparisons (semantic entropy, input-only classifiers)
- [ ] Dataset construction pipeline
- [ ] Evaluation framework

## Contact

**Vaibhav Jain** - [vaibhav.jain.ml@gmail.com](mailto:vaibhav.jain.ml@gmail.com)

Feedback, pointers to related work, and collaboration are welcome. Open an issue or reach out directly.

## License

This work is shared for academic discussion and feedback. Please cite appropriately if you build on these ideas.
