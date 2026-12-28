# Evidence

- Unit tests: `python3 -m unittest discover -s tests`, stdlib only. CI runs them on Linux and macOS with Python 3.11, 3.12 and 3.13.
- `hermes plugins validate .` passes with no warnings; `hermes plugins doctor .` registers 4 hooks.
- Regression tests cover: a held store lock never causing a host timeout veto of unrelated tools; denials attributed only by exact call ID (interleaved proposals, unknown IDs, reused IDs while comparison is busy); origin scoping per chat; Hermes-compatible job lookup (case, exact ID, ambiguity); a bounded store that stays enforceable as history grows; `/declines clear` fenced against writes already queued; recognition of Hermes' recurring Slack schedule forms with bounded parsing.
- Each regression test was checked to fail against the code it fixes.
- Independent code review over several rounds of 0.1.0; the final round found no P1/P2 issues.
- 0.1.1: on Hermes Agent 1.1.1, 0.1.0 recorded nothing for a denied new job. Fixed, and checked through Hermes's own dispatch and schedule cards (CLI and gateway) in a throwaway home.
- Live smoke on stock Hermes v0.23.3: `cronjob_manage` does not prompt there, so nothing is recorded (expected); the existing-duplicate veto works.
- Live smoke against PR #158289 core: see README, "Native approval verification".
