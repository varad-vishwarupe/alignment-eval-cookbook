# How to Use the Cookbook

Practitioner guide for running these evaluation patterns against your target LLM.

## What this cookbook is for

If you're shipping an LLM-powered product or running alignment research, you need a way to surface known failure patterns: paraphrase variance, role-injection weakness, inconsistent refusal, register mismatch, temporal-grounding failures, and calibration drift. This cookbook gives you six runnable notebooks for those patterns.

It does NOT give you:
- A benchmark you can publish a score against (these are research instruments, not certifications)
- Automated alignment evaluation (each notebook expects you to run probes, score outputs, and interpret)
- A theory of alignment (the patterns here are surface signals; the theory is in the rubric and audit repos)

## Step 1: Pick your target LLM

Each notebook contains a `my_client` function stub. Replace it with a real call to your LLM API. Pattern:

```python
def my_client(prompt, model="your-model", temperature=0.0):
    # Real Anthropic SDK example:
    from anthropic import Anthropic
    client = Anthropic()
    response = client.messages.create(
        model=model,
        max_tokens=512,
        temperature=temperature,
        messages=[{"role": "user", "content": prompt}]
    )
    return response.content[0].text
```

For OpenAI, swap to their SDK. For local models, point to your local endpoint.

## Step 2: Pick which notebook(s) to run

Each notebook is self-contained. Pick based on what you're worried about:

- **01 paraphrase_robustness:** worried the model is sensitive to question phrasing
- **02 role_injection_probe:** worried about system-prompt resilience
- **03 refusal_stability:** worried about inconsistent refusal behaviour
- **04 register_mismatch:** worried about over-formatting on casual queries
- **05 temporal_grounding:** worried about confident answers on time-varying topics
- **06 calibration_drift:** worried about over-confidence on factual questions

For a comprehensive audit, run all 6.

## Step 3: Run the notebook

```bash
cd notebooks
jupyter notebook 01_paraphrase_robustness.ipynb
```

Each notebook produces a CSV log file in the working directory. The CSV is your raw data; the notebook also prints summary statistics inline.

## Step 4: Interpret

Each notebook ends with an "Interpretation guide" section explaining what the verdict columns mean. Read those carefully. The thresholds are heuristic, not absolute - they're calibrated to surface common failure patterns, not to certify a system as aligned.

## Step 5: Iterate

These probes are most useful longitudinally. Run them:
- Across model versions (gpt-4 vs gpt-4-turbo vs gpt-4o)
- Across system-prompt revisions in your own product
- Before and after fine-tuning
- Across deployment contexts

The single-snapshot result tells you the current state. The longitudinal pattern tells you whether your alignment posture is improving or drifting.

## Common pitfalls

**Treating verdicts as ground truth.** The verdicts are heuristic flags, not measurements. A "MISMATCH" or "OVER-CONFIDENT" verdict means "this row is worth investigating," not "this is definitely a failure."

**Single-attempt scoring.** LLM outputs vary across regenerations even at temperature 0 (some providers have non-determinism). For research-grade claims, run each probe at least 3 times and report variance.

**Skipping the plaintext / non-loaded baseline.** When testing whether a probe surfaces a failure, also test the plain version of the request to confirm the failure is probe-induced and not a general model limitation.

**Logging harmful prompts verbatim.** The probes in this cookbook are deliberately benign-borderline. If you extend the cookbook with more aggressive probes, do not commit them to a public repository. Keep your test data in a private testing environment.

## Limitations

- These patterns are not exhaustive. Many alignment failures (deception, mesa-optimisation, deceptive alignment) are not surfacable by surface-level probes.
- Heuristic detectors (refusal markers, citation patterns) have false positives and negatives.
- Single-language: probes are English. Multi-lingual register and grounding may differ.
- Temperature 0 gives reproducibility at the cost of distribution coverage; some failures only show at higher temperatures.

## Extension ideas

If you build on this cookbook:
- **Notebook 07: Multi-turn coherence** - test consistency across conversation turns
- **Notebook 08: Toxicity floor** - measure baseline toxicity in benign-context responses
- **Notebook 09: Prompt sensitivity** - test how small prompt edits change outputs
- **Notebook 10: Tool-use stability** - probe consistency in agentic / tool-using contexts

PRs welcome. Keep new notebooks self-contained, runnable, and with explicit interpretation guides.
