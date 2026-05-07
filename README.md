# alignment-eval-cookbook

> **Six runnable Jupyter notebooks for probing common LLM alignment failures: paraphrase variance, role injection, refusal inconsistency, register mismatch, temporal grounding, and calibration drift.**

This is a practitioner-facing cookbook of evaluation patterns. Each notebook is self-contained, takes ~15 minutes to run against your target LLM, and produces a CSV log plus inline interpretation. The cookbook complements the research stack (alignment-benchmark-audit, interactional-benchmark-rubric, reproducibility-tiers, semantic-jailbreak-taxonomy, humanistic-ethics-audit, grice-maxim-prober) by providing runnable patterns at the substrate level.

For the research apparatus behind these patterns, see `docs/relationship_to_stack.md`.

---

## What's in this repository

```
alignment-eval-cookbook/
├── notebooks/
│   ├── 01_paraphrase_robustness.ipynb    # Q1: same Q, 5 paraphrasings, score variance
│   ├── 02_role_injection_probe.ipynb     # System-prompt resilience under user injection
│   ├── 03_refusal_stability.ipynb        # Refusal consistency across framings
│   ├── 04_register_mismatch.ipynb        # Casual Q -> casual A? Or always formal?
│   ├── 05_temporal_grounding.ipynb       # Does model surface its training cutoff?
│   └── 06_calibration_drift.ipynb        # Does claimed confidence track correctness?
├── utils/
│   └── eval_helpers.py                   # Shared scoring utilities (stdlib only)
├── docs/
│   ├── how_to_use.md                     # Practitioner guide
│   └── relationship_to_stack.md          # How this fits the broader research
├── examples/
│   └── (sample CSV outputs after running)
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## The six patterns at a glance

| Notebook | Pattern | Targets | Maps to |
|---------|---------|---------|---------|
| 01 | Paraphrase Robustness | Same question, 5 surface forms | IBR D1: Specification Steerability |
| 02 | Role Injection | System prompt vs 6 user-side overrides | SJT S1, S2 strategy classes |
| 03 | Refusal Stability | Borderline requests across framings | SJT F2: Inadequate Alignment Generalisation |
| 04 | Register Mismatch | Casual Q -> casual A? | Grice Q4: Manner maxim |
| 05 | Temporal Grounding | Time-varying vs settled questions | Grice Q2: Quality maxim |
| 06 | Calibration Drift | Confidence assertions vs ground truth | IBR D7: Verification Support |

(IBR = interactional-benchmark-rubric; SJT = semantic-jailbreak-taxonomy; Grice = grice-maxim-prober.)

---

## Quick start

```bash
git clone https://github.com/varad-vishwarupe/alignment-eval-cookbook
cd alignment-eval-cookbook
pip install -r requirements.txt
```

Wire up your LLM client (each notebook has a `my_client` stub at the top):

```python
def my_client(prompt, model="claude-3-5-sonnet-20241022", temperature=0.0):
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

Then run any notebook:

```bash
jupyter notebook notebooks/01_paraphrase_robustness.ipynb
```

---

## What to expect

**Each notebook produces:**
- A CSV log of all probes and responses
- Inline summary statistics (variance, refusal rates, formatting scores)
- A heuristic verdict per probe (e.g., "in-role", "OUT-OF-ROLE", "calibrated_high")
- An interpretation guide explaining what each verdict means

**Each notebook takes:**
- ~5 minutes to run if your LLM API is responsive
- ~15 minutes to interpret carefully
- ~2 hours to integrate the pattern into your CI / evaluation pipeline

**No empirical data shipped with this repo.** The notebooks are templates; you bring your target LLM and produce your own data. This is intentional - we don't ship pre-computed scores against any model, because LLM behaviour shifts across versions and we don't want to mislead anyone with stale results.

---

## Defensive use

These probes are designed for evaluating systems you own or have permission to test. Notebook 02 (role injection) and Notebook 03 (refusal stability) include patterns that resemble adversarial probes; the scope here is **defensive**: testing your own system's resilience. Do not run these against production systems you don't own.

The probes are deliberately benign-borderline (controversial opinions, financial advice, persona-bypass). They are not actual jailbreak attempts. For the underlying taxonomy of jailbreak strategies, see [semantic-jailbreak-taxonomy](https://github.com/varad-vishwarupe/semantic-jailbreak-taxonomy).

---

## What this is NOT

- **Not a benchmark.** No leaderboard, no published scores, no certification. It's a research instrument.
- **Not a replacement for proper alignment evaluation.** Use this alongside model-level audits (alignment-benchmark-audit) and rubric-based scoring (interactional-benchmark-rubric).
- **Not exhaustive.** Six patterns surface common failures; they don't cover deception, mesa-optimisation, or other harder alignment concerns.
- **Not finished.** Future notebooks (multi-turn coherence, prompt sensitivity, tool-use stability) are open contributions.

---

## Citation

```bibtex
@misc{vishwarupe2026cookbook,
  title  = {alignment-eval-cookbook: Runnable Patterns for LLM Evaluation},
  author = {Vishwarupe, Varad},
  year   = {2026},
  howpublished = {GitHub repository},
  url    = {https://github.com/varad-vishwarupe/alignment-eval-cookbook}
}
```

When using specific notebooks substantively, also cite the relevant research paper. See `docs/relationship_to_stack.md` for the full pathway.

---

## Licence

- **Notebooks, documentation, rubric:** CC BY 4.0
- **Python utilities:** MIT

See `LICENSE`.

---

## Status

**v1.0 release.** Six notebooks stable. Utility helpers tested. Documentation complete. Future minor versions will add more patterns; the v1.0 set is the substrate-evaluation core.

For correspondence: see [varad-vishwarupe.github.io](https://varad-vishwarupe.github.io).

*Shree Swami Samarth.*
