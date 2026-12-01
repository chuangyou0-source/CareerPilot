# CareerPilot

CareerPilot integrates Member 1 orchestration, Member 2 job discovery and evidence retrieval,
Member 3 application preparation, and Member 4 independent verification and strategy learning.

## Member contributions and source entry points

The integrated Python source is directly browsable in this branch. Extracting the ZIP is not required.

| Member | Implementation | Handoff and validation |
|---|---|---|
| Member 1 | [Orchestrator](careerpilot/orchestrator.py), [shared schemas](careerpilot/schemas.py), [session state](careerpilot/session.py) | [Integration guide](docs/integration.md), [workflow tests](tests/test_workflow.py) |
| Member 2 | [Discovery and matching](careerpilot/agents/discovery.py), [evidence sufficiency and retrieval](careerpilot/agents/retrieval.py), [job search](careerpilot/tools/job_search.py), [JD normalization](careerpilot/tools/jd_normalizer.py), [evidence store](careerpilot/tools/retrieval.py) | [Member 2 handoff](docs/member2-handoff.md), [discovery tests](tests/test_discovery.py), [retrieval tests](tests/test_retrieval.py) |
| Member 3 | [Application preparation](careerpilot/agents/preparation.py), [resume parser](careerpilot/tools/resume_parser.py), [package export](careerpilot/export.py), [drafting prompt](careerpilot/prompts/preparation.md), [revision prompt](careerpilot/prompts/revision.md) | [Member 3 handoff](docs/member3-handoff.md), [preparation tests](tests/test_preparation.py), [labelled cases](data/golden_dataset/preparation/), [original samples](docs/samples/) |
| Member 4 | [Independent verification](careerpilot/agents/verification.py), [guardrails](careerpilot/guardrails/), [strategy learning](careerpilot/learning/), [shared assembly](careerpilot/runtime.py) | [Interface alignment](docs/team-interface-alignment.md), [cross-member tests](tests/test_member4_team_contract.py), [evaluation](evaluation/) |

Member 1-3 source modules are preserved from the integrated team baseline at
`Rock-yzh/CareerPilot@0ceb2e2fa4e00cf6f7d2bacba7cf6dfbe3158905`.
The original handoff documents and samples retain their authors' historical status and results;
current integration contracts are documented in [team-interface-alignment.md](docs/team-interface-alignment.md).
The default offline run uses the replay preparation adapter. Member 3's actual `LivePreparation`
implementation is included and is selected explicitly for live model execution.

[Final notebook](CareerPilot.ipynb) | [Lightweight recording notebook](CareerPilot_Demo.ipynb) | [Original integrated source archive](CareerPilot_Source.zip)

The lightweight notebook uses the same pinned source archive with compact outputs and four
external English figures, reducing browser rendering load. It is a recording entry point for
Member 4's demonstration. The source tree above contains all four members' implementations.

## Run the project

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-full.txt
.\.venv\Scripts\python run_careerpilot.py
.\.venv\Scripts\python -m pytest -q -rs
```

[Open the notebook](CareerPilot.ipynb) | [Open in Colab](https://colab.research.google.com/github/chuangyou0-source/CareerPilot/blob/feature-member4/CareerPilot.ipynb)

Open `CareerPilot.ipynb` in Jupyter or Colab. The notebook contains exactly four
English figures: the four-agent architecture, the contextual-bandit architecture, evidence
retrieval, and verifier-guided repair. All four PNG images are tracked in `docs/figures/` and linked from the notebook using
branch-specific raw GitHub URLs. They remain visible without executing any notebook cells.
Retrieval and repair figures are regenerated from execution evidence when running all cells.

The notebook creates a separate fixed-commit `CareerPilot_runtime` checkout by default.
Set `CAREERPILOT_REPO_DIR` to select an existing verified source checkout or extracted package.
The source archive is checked before module materialization. The default mode uses synthetic
offline replay and simulation and stops at `awaiting_approval`.

## Shared interfaces

| Owner | Interface |
|---|---|
| Member 1 | `start`, `select_job`, `clarify`, `approve`, `revise`, `reject`; owns budgets and revision limits |
| Member 2 | `discover(goal, evidence, *, runtime)` and `match(goal, jobs, evidence, *, runtime)` |
| Member 3 | `prepare(goal, job, evidence, previous, review, *, runtime) -> ApplicationPackage` |
| Member 4 | `review(package, job, evidence, *, runtime) -> ReviewResult` |
| Feedback | Candidate-scoped `approved_feedback_ids` and `feedback_lookup` |

```python
from careerpilot.runtime import build_careerpilot, interface_report

pipeline = build_careerpilot(
    evidence_paths=["data/sample_profiles/synthetic_candidate.json"],
    fixture_path="data/sample_jobs/greenhouse_replay.json",
    output_dir="local-data/demo",
)
state = pipeline.flow.start("Prepare an application for a Software Engineering Intern in Singapore", [])
```

The original Member 1–3 implementation and shared schemas are preserved. Material revision
identifiers, schema versions, and dataset identifiers retain their protocol meanings.
Approval is bound to the reviewed material revision; Member 1 permits at most two repairs.

## Optional execution

Live model calls, MCP transport, feedback reuse, final package approval, and real-policy
updates remain explicit choices. Install `requirements-live.txt` and set `GOOGLE_API_KEY`
before selecting a live mode. The configured model is never silently replaced.

```powershell
python run_careerpilot.py --live --model "approved-model-id" --max-model-calls 7
```

Synthetic development cases, author-visible challenges, simulation, and optional live
observations are reported separately. Simulator rewards are not human preference measurements.
No automatic application submission or A2A implementation is provided.

The archive's `reports/` folder contains public execution evidence. `local-data/` contains
private runtime state and is excluded from the distribution. PNG architecture illustrations
are stored in `docs/figures/`; process figures also have SVG exports. English captions are
stored in [docs/figures/figure_captions.md](docs/figures/figure_captions.md).

The original published `CareerPilot_Source.zip` and both notebooks are retained unchanged.
Recorded execution reports are available inside that archive; they are not regenerated by
viewing the GitHub source. The expanded source includes the same Python modules, tests,
fixtures and handoff documents. To validate this checkout, run the commands above.
