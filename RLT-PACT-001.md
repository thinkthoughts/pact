# RLT-PACT-001 — Pre-meeting baseline
Status: PARTIAL REPRODUCTION; see results below. Intake 2026-12-17; upstream qizwiz/pact at 4acb596c1c01ef8a19b8b44eb6d567282eb6be9e. RLT-RV comparison target: thinkthoughts/rlt-rv at 13a546f190411fe6af40b51342e4a4a8aa9c2c9d (default branch snapshot).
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

## Results — 2026-12-17
Claude reported 849 passed, 66 skipped on Python 3.11 and 3.12. VPS terminal transcript (user supplied, Python 3.10 requested) reports 846 passed, 69 skipped, 232 warnings in 13.86 s, exit 0. Total 915 in each; exact skip reasons pending. 
VPS checks: clone 0; CI environment 0; baseline 0; refactor install 0; declared grammar gate 0 (expected 2, DIFFERS); declared selftest 0; explicit grammar pin install 1 (expected 0, DIFFERS); subsequent selftest 0; Lean installation 0; invalid proof rejection 0; changed statement acceptance 0; sorry acceptance 0. No timeout reported. Subsequent selftest does not establish that failed pin installation succeeded. Dependency discrepancy unresolved pending pip freeze and stderr. Lean v4.37.1 requested by harness; raw version output not yet inspected.
Claude reports additional axiom replacement acceptance and six expected outcomes with a stricter single-theorem oracle; these were not replayed on VPS. Custom rules were necessary; do not claim built-in rules automatically produce these rewrites. Ordinary elaboration does not establish statement identity or absence of sorry/axioms. 
Registered RLT-RV pin reportedly contains no Python, so clean scan is vacuous. Supplementary scan of rlt-rv-005 is outside registered scope: Claude reports 49 findings, eight inaccurate as stated, and three reproduced crashes. Keep details private pending independent review.
VPS archive reported SHA-256: e5aa6d6117fb6effc8e65e010467ad409193cbf5a212cf5e1391c3b623d7af06. Archive itself not yet received or hash-verified; transcript only. Go, TLC, lint and stricter oracle VPS replay not established.
Status: partial reproduction, disagreements preserved. No upstream submission.

## VPS diagnostic reconciliation — 2026-12-17
User-supplied diagnostic transcript confirms Ubuntu 22.04.5 LTS, x86_64, kernel 6.8.0-138-generic, Python 3.10.12, Git 2.34.1, non-root uid 1001, Lean 4.37.1 commit 6be762c4573d467cf3159beda61a8e74cc269a36. SBCL absent.
Resolved refactor environment before and after failed pin attempt: tree-sitter==0.26.1 and tree-sitter-language-pack==1.23.1. pip reported no matching distribution for tree-sitter==0.27.0 in this environment. Ordinary rewrite and selftest succeeded with the original pair. This explains the difference from the reviewer-reported 2.x grammar import failure; no universal failure asserted, nor is the reason for pip's version availability established. The pin installation remains FAIL, not a successful pinned replay.
VPS baseline skips identify unavailable optional dependencies semgrep, mypy, beniget, scipy, Java/TLC, gudhi, tree-sitter TypeScript/JavaScript and refactor extra. Exact three-test difference against the reviewer environment remains unreconciled without per-test comparison. 846 passed + 69 skipped = 915; 232 warnings; 13.86 s. No failed tests.
User transcript reports 27/27 evidence manifest entries OK and matching archive SHA-256 e5aa6d6117fb6effc8e65e010467ad409193cbf5a212cf5e1391c3b623d7af06. VPS archive bytes not received; no independent local digest verification claimed. Central Lean controls reproduced; stronger oracle and RLT-RV supplementary scan remain reviewer-only. No upstream submission.
