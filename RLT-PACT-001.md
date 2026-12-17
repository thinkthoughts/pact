# RLT-PACT-001 — Pre-meeting baseline
Status: PENDING EXECUTION. Intake 2026-12-17; upstream qizwiz/pact at 4acb596c1c01ef8a19b8b44eb6d567282eb6be9e. RLT-RV comparison target: thinkthoughts/rlt-rv at 13a546f190411fe6af40b51342e4a4a8aa9c2c9d (default branch snapshot).
## Reproduction
Use a disposable unprivileged workspace without API credentials. Review source before execution. Record OS, Python, dependency versions, exit codes, wall time and logs. From a fresh clone of upstream pinned to the SHA above:
```sh
python3 -m venv .venv
. .venv/bin/activate
pip install z3-solver hypothesis pytest networkx requests black ruff anthropic pydriller python-dotenv
pip freeze
PYTHONPATH=. pytest . -q --ignore=go --ignore=test_go_checker.py --tb=short
```
This mirrors the Python CI lane; Go, TLC and lint are separate lanes, not implied by Python success. Dependencies are not locked by this command; preserve resolved versions.
## Follow-on checks
- Inspect rewrite implementation and oracle contract before executing; use disposable fixtures with an accepted rewrite, rejected rewrite, and changed theorem statement that still elaborates. Record whether statement identity is independently enforced. Pin Lean and grammar versions.
- Inspect whether the local absolute oracle paths in pyproject.toml affect portable execution; do not label a defect until reproduced.
- Inspect TLC workflow shell behavior and test nonzero exit propagation; GitHub Actions shell defaults may affect the result.
- Install the pinned package in a separate environment; inspect CLI help; run read-only analysis on a fresh pinned RLT-RV checkout. Preserve findings and independently reproduce witnesses before labeling defects. No fix/apply, LLM calls or credentials.
## Verdicts
PASS = specified check completed with expected result; FAIL = completed with contrary result; UNSUPPORTED = capability unavailable; TIMEOUT = execution exceeded declared bound; BLOCKED = prerequisite missing. Pending checks are not results.
No upstream submissions or collaboration scope before Jonathan's guidance.