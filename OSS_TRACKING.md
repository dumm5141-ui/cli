# OSS contribution tracking

Upstream: https://github.com/prooflinedev/cli

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial upstream triage
- Upstream main tree at 430cb447c60733a20a8767db7e671e491c7034a6. README welcomes changes to hand-written installer/src/scripts/tests, but asks for issues instead of PRs for generated contract and workflows.
- Search returned 20 open unassigned issues; none had MEMBER/OWNER/COLLABORATOR author association. Existing open PRs cover many recent bugs. No issue selected. Read AGENTS.md and recheck before any future work.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.

## 2026-12-04 — cycle 97
- Proofline: 20 unassigned issue listings screened. #128 -> open #129; #112 -> open #116; #125 -> open #126 (keyword search, exact issue search empty). #105 -> closed unmerged #106, no comments returned, but current src/git.rs diff explicitly passes --ignore-submodules=none and --submodule=short. Actual local Git 2.47.3 temporary parent/submodule fixture ran current argument list against short/log/diff configurations and ignoreSubmodules=all: four checks passed, pinned output contains one diff header and Subproject commit, not nested file content; unpinned log has zero diff headers and unpinned diff exposes nested file content. This validates Git arguments, not Rust CLI end-to-end. cargo/rustc not found on PATH. No new upstream code/PR. Optics #1603 open, mergeable, unchanged head. Automation unchanged.

## 2026-12-04 — cycle 98
- Keyword PR screening found open #124 for #123 and open #103 for #85, plus open #138 overlapping #112. Current Windows workflow builds release and exercises three commands; full test/clippy still absent and #103 addresses part of the scope. #160 is a broad refactor proposal with overlap risk across many PRs; no implementation attempted. Actual container command -v cargo rustc rustup git node pnpm found only git/node; no usual Rust install directories found; git 2.47.3; git ls-remote https://github.com/prooflinedev/cli.git HEAD exited 128 (DNS resolution). No new product code, tests, upstream PR or automation changes.

## 2026-12-05 — rotation preflight
- Current instructions: recurring engineering is authorized separately from the read-only notification task. Rediscover forks, prioritize verified maintainer/member-authored issues, respect contribution/AI policies, avoid credible competing PRs, and maintain independent branches and exact-SHA validation. Reuse this ledger and existing cycle files; never include tracking records in upstream contributions.
- Existing fork validation PR #1, head 5515c237279223b1cd4e41e9628c957e6cd3cdd1: native Checks run https://github.com/dumm5141-ui/cli/actions/runs/47462027628 completed successfully. Job details confirm Windows release build/archive and Linux cargo fmt, clippy, test, and deny steps passed. This is fork validation, not upstream acceptance. Upstream issue https://github.com/prooflinedev/cli/issues/123 has author association NONE; competing https://github.com/prooflinedev/cli/pull/124 is open and supplies a plausible fix and reported tests addressing the same acceptance criteria. Do not submit the competing candidate unless maintainers request it or fresh evidence establishes a nonduplicative need. No new contribution or test run initiated.
