# CareerPilot — Member 4

Independent verification, bounded revision, evidence retrieval, and safety-constrained
contextual-bandit strategy learning through the shared team interfaces.

[View the notebook](CareerPilot.ipynb) · [Open in Colab](https://colab.research.google.com/github/chuangyou0-source/CareerPilot/blob/feature-member4/CareerPilot.ipynb) · [Download the complete integrated source project](CareerPilot_Source.zip)

## Run the notebook

Open `CareerPilot.ipynb` in Colab and run all cells. Its default execution creates a separate
fixed-commit runtime checkout, materializes Member 4 modules, runs the offline demonstrations,
and records test and evaluation evidence. Live model and protocol calls remain opt-in.

The notebook contains exactly four English figures. Their PNG files are tracked in
`docs/figures/` and use branch-specific raw GitHub URLs so they display without executing code.

| Figure | Content |
|---|---|
| 1 | Responsible four-agent workflow |
| 2 | Safety-constrained contextual-bandit strategy learning |
| 3 | Evidence-gap detection and bounded retrieval: Python and SQL |
| 4 | Verifier-guided revision: unsupported v1 claim, error code, evidence-linked v2 |

## Run the complete source project

Download and extract `CareerPilot_Source.zip`, then open a terminal inside its `CareerPilot`
folder. The archive includes the integrated Member 1–4 modules, synthetic fixtures, dependencies,
tests, the notebook, figure assets, and public execution reports.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-full.txt
.\.venv\Scripts\python run_careerpilot.py
.\.venv\Scripts\python -m pytest -q -rs
```

The inherited repository files retain the original team baseline. The ZIP provides the complete
integrated source snapshot; the notebook is the Member 4 demonstration entry point.

## Recorded validation

- 71 notebook code cells executed without error in the validated offline run.
- Full regression: 365 passed, 26 skipped (optional dependencies and a separate async bridge).
- Separate offline async bridge: 12 passed.
- Python and SQL evidence retrieval: one query per fact key.
- One controlled revision: `unmapped_claim`, material v1 to v2, re-verification `pass`.
- Final workflow status: `awaiting_approval`; no human approval is inferred from verifier success.

Synthetic development, author-visible challenges, and simulator results retain their separate
interpretation limits. Simulated rewards are not measured human preference. No automatic
application submission is implemented. The archive excludes private runtime state and credentials.

## Team provenance

This branch builds on the team's CareerPilot fork. The integrated notebook pins its team source
baseline to `0ceb2e2fa4e00cf6f7d2bacba7cf6dfbe3158905` from `Rock-yzh/CareerPilot`.
See the archived handoff and provenance documents for the shared interfaces and component sources.
