# Investigating Internal LLM Representations Under Intent Ambiguity

> **Status:** Early-stage research — work in progress

## What This Is About

Large language models silently resolve ambiguity. When a user instruction is underspecified, the model commits to one interpretation using its training prior — without flagging that a consequential decision was made. The output looks confident regardless of whether the model was choosing between genuinely competing interpretations or executing an unambiguous instruction.

**The core research question:** Do the internal representations of LLMs encode detectable signals when the model is resolving an ambiguity about user intent — and can these signals be distinguished from the representations produced during unambiguous generation?

This is fundamentally a question about the *geometry of the representation space* under conditions of pragmatic uncertainty, not about any specific detection mechanism.

## Scoping: Pragmatic Specification Gaps (PSGs)

To make this tractable, we focus on a specific and well-defined form of ambiguity we call a **Pragmatic Specification Gap (PSG)**: a situation where a user instruction omits a decision-relevant parameter, multiple valid interpretations exist, and the model silently commits to one.

We explicitly **exclude** from scope:
- Generalized factual uncertainty or hallucination
- Broad linguistic ambiguity (e.g., word sense disambiguation)
- Task vagueness or poorly formed instructions
- Confidence calibration of the output distribution

The focus is on cases where the model produces a *technically valid* output that *silently violates* the user's implicit intent.

### Concrete Example

> **Instruction:** "Implement the loss function for Bootstrapped DQN per Osband et al. 2016."
>
> The original paper uses a vanilla Bellman error, but the LLM generates a Double DQN loss — because Double DQN dominates the training data. The code compiles, passes tests, but implements the wrong algorithm. The model made a consequential assumption without surfacing it.

## Research Direction

The central hypothesis is that when a model encounters a PSG — where the user's specific context conflicts with the model's training prior — this internal conflict should be detectable in intermediate representations, even though it is collapsed into a single confident output.

One possible approach is lightweight probing on hidden states combined with contrastive decoding for clarification. But the specific detection mechanism is a **replaceable module** — the scientific contribution is in establishing whether and how the representation space encodes intent ambiguity, not in any particular classifier architecture.

Directions under exploration include:
- **Representation analysis:** Characterizing what hidden states look like under PSG vs. non-PSG conditions
- **Lightweight probing:** Training external classifiers on frozen model representations
- **Contrastive decoding:** Sampling diverse continuations and clustering by semantic equivalence to surface axes of ambiguity
- **Dataset construction:** Building a labeled corpus of PSG instances with associated internal representations

Based on initial results, the direction may pivot — the methodology serves the question, not the other way around.

## Concept Note

📄 **[Research Concept Note (PDF)](research_concept_note.pdf)** — A short document describing the motivation, problem definition, proposed approach, and open questions.

## Status & Roadmap

This is early-stage research. The concept note describes a hypothesis and a methodology; empirical validation is ongoing.

- [x] Problem formulation and scoping
- [x] Literature positioning
- [ ] Preliminary probing experiments
- [ ] Baseline comparisons (incl. semantic entropy, input-only classifiers)
- [ ] Dataset construction pipeline
- [ ] Evaluation framework

## Contact

**Vaibhav Jain** — [vaibhav.jain.ml@gmail.com](mailto:vaibhav.jain.ml@gmail.com)

Feedback, pointers to related work, and collaboration are welcome. Open an issue or reach out directly.

## License

This work is shared for academic discussion and feedback. Please cite appropriately if you build on these ideas.
