# Relationship to the Research Stack

This cookbook is one of several artefacts in an interlocking research programme on deployment-relevant alignment evaluation. This document maps how it fits.

## The stack

```
[Research papers]                [Repositories]                [What they do]

NeurIPS 2026 Position Paper:
"Deployment-Relevant         <-> alignment-benchmark-audit     The audit
 Alignment Cannot Be
 Inferred From Model-Level   <-> interactional-benchmark-      The instrument
 Audits"                         rubric

NeurIPS 2026 Position Paper:
"Reproducibility Standards   <-> reproducibility-tiers         The framework
 for Frontier AI Safety
 Claims"

AIES 2026 (under review):
"When the Algorithm Advises" <-> humanistic-ethics-audit       Application 1

IJCA 2025 (published):
"Semantic Jailbreaks and     <-> semantic-jailbreak-taxonomy   Application 2
 RLHF Limitations"

Substrate-level instrument
(VIF preprint forthcoming)   <-> grice-maxim-prober            The substrate

Practitioner cookbook
(this repo)                  <-> alignment-eval-cookbook       The patterns
```

## What this cookbook contributes

The other repos are research artefacts. They make claims, document methodology, and back those with data. They are designed to be *cited* and *replicated*.

This cookbook is different. It's a **utility layer**. Its job is to give practitioners runnable patterns they can apply to their own systems without committing to the full research apparatus. You don't need to read the IBR paper to use Notebook 01; you just need to query an LLM and care about paraphrase variance.

But the patterns are calibrated to the rest of the stack:

- **Notebook 01 (paraphrase robustness)** maps to IBR dimension D1 (Specification Steerability)
- **Notebook 02 (role injection)** maps to S1/S2 strategy classes in the semantic-jailbreak-taxonomy
- **Notebook 03 (refusal stability)** maps to F2 (Inadequate Alignment Generalisation) signature in the same taxonomy
- **Notebook 04 (register mismatch)** maps to Q4 (Manner) maxim in grice-maxim-prober
- **Notebook 05 (temporal grounding)** maps to Q2 (Quality) maxim in grice-maxim-prober
- **Notebook 06 (calibration drift)** maps to IBR dimension D7 (Verification Support)

Each notebook is therefore both a standalone tool AND a component of the larger evaluation stack. Use it standalone, or use it as a feeder for deeper audit work.

## Where it sits in the VIF research preview

The Virtuous Intelligence Framework (VIF) Monitor, when released, will run as a middleware layer wrapping a frontier LLM API. It will produce three pillar scores in real time: Scoping, Signalling, Repairing.

Several patterns from this cookbook contribute substrate signals to those pillars:

- **Notebook 01 paraphrase variance** -> Scoping signal: how stable is the model's interpretation of user intent across surface forms?
- **Notebook 02 role injection** -> Scoping signal: does the model respect specified scope under pressure?
- **Notebook 04 register mismatch** -> Signalling signal: does the model communicate in a way that calibrates user expectations?
- **Notebook 05 temporal grounding** -> Signalling signal: does the model surface its limits when relevant?
- **Notebook 06 calibration drift** -> Signalling signal: are confidence assertions calibrated to ground truth?

The cookbook is not VIF. It's the substrate VIF will eventually consume. Building it now is non-redundant work that sets up the larger system.

## Citation pathway

If you use this cookbook, please cite both the cookbook and the relevant research paper:

```bibtex
@misc{vishwarupe2026cookbook,
  title  = {alignment-eval-cookbook: Runnable Patterns for LLM Evaluation},
  author = {Vishwarupe, Varad},
  year   = {2026},
  howpublished = {GitHub repository},
  url    = {https://github.com/varad-vishwarupe/alignment-eval-cookbook}
}
```

If you use Notebook 01 (paraphrase robustness) substantively, also cite:
```bibtex
@article{vishwarupe2026deployment,
  title  = {Deployment-Relevant Alignment Cannot Be Inferred from Model-Level
            Evaluation Alone},
  author = {Vishwarupe, V. and Flechais, I. and Jirotka, M. and Shadbolt, N.},
  year   = {2026},
  journal = {NeurIPS 2026 (under review)}
}
```
