# GitHub issue and sprint index

Approved setup; actual GitHub issues verified open. Governance [#1](https://github.com/medevacvii/ColosseumV3/issues/1).

| Issue | Scope | Sprint dates | Dependency |
|---|---|---|---|
| [#2](https://github.com/medevacvii/ColosseumV3/issues/2) | [AI-01] Development environment and TDD foundation | S01 — Dec 7–19 2026 | None |
| [#3](https://github.com/medevacvii/ColosseumV3/issues/3) | [AI-02] Actor features and rule-based intelligence | S02 — Jan 4–17 2027; S03 — Jan 18–31 2027 | #2 |
| [#4](https://github.com/medevacvii/ColosseumV3/issues/4) | [AI-03] Synthetic training data generation | S04 — Feb 1–14 2027 | #3 |
| [#5](https://github.com/medevacvii/ColosseumV3/issues/5) | [AI-04] Neural network training and evaluation | S05 — Feb 15–28 2027; S06 — Mar 1–14 2027 | #4 |
| [#6](https://github.com/medevacvii/ColosseumV3/issues/6) | [AI-05] ONNX, C++ and Blueprint integration | S07 — Mar 15–28 2027; S08 — Mar 29–Apr 11 2027 | #5 |
| [#7](https://github.com/medevacvii/ColosseumV3/issues/7) | [AI-06] Actor perception and persistent memory | S09 — Apr 12–25 2027; S10 — Apr 26–May 9 2027 | #6 |
| [#8](https://github.com/medevacvii/ColosseumV3/issues/8) | [AI-07] Multi-actor interaction and social intelligence | S11 — May 10–23 2027 | #7 |
| [#9](https://github.com/medevacvii/ColosseumV3/issues/9) | [AI-08] System validation and MVP release | S12 — May 24–Jun 6 2027 | #8 |

Before each task and commit, agents search open AND closed issues, confirm scope/state/criteria and reuse matches. Never ask the user to look up numbers. No match: stop and flag; create only with authorization. Use Refs #N for partial or review-pending work. Closes #N only after every story and full issue acceptance, with closure intended; default-branch merge may trigger closure. Include references in API messages and PR descriptions; verify actual SHA/message/issue links after commit. For governance docs use Refs #1. See root AGENTS.md and .gitmessage.txt. No native Projects board is implied. Update progress only from actual evidence. Sundays off; pause Dec 21–Jan 3.

## S01 approval and schedule exception
S01 scope approved by product owner on 2026-12-06. Revised execution window: December 7–19, 2026; no implementation on Sunday December 6 or 13. Holiday pause December 21–January 3. Later sprint dates are original provisional targets requiring replanning before S02; no later sprint authorized.

## Replanning approval — 2026-12-16

The product owner approved the revised roadmap through
June 6, 2027. These dates supersede the previous
provisional schedule and resolve the S01/S02 overlap.

Sundays remain rest days. The Dec 21–Jan 3 holiday
break is preserved.

S01-01 owns environment reproducibility and clean-checkout
verification. S01-02 owns the automated pytest and
RED/GREEN/REFACTOR demonstration.

Dependencies, all 48 stories and explicit acceptance
requirements remain unchanged. Later sprints require
separate authorization.

Refs #1, Refs #2.
