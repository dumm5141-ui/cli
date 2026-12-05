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

## 2026-12-05 — interactive #167 hooks uninstall isolation
- Verified parent prooflinedev/cli, current main 8def16d415821122a0354173b539dbadd874e457. Issue #167 open, author association NONE, no assignee, timeline empty. Number search did not find an exact fix; phrase search `hooks uninstall` found open #129, whose inspected patch changes install advice/PATH guard only, not uninstall directory selection. Recheck competing work before upstream submission. AGENTS.md requires chronological current coding-session user prompts in hidden PR body comment for outside contributors. No CONTRIBUTING.md at exact base.
- Retrieved actual src/hooks.rs and src/git.rs: install skips core.hooksPath; uninstall previously called git::hooks_dir (rev-parse --git-path hooks). Local /mnt/data/proofline-validation/test_hook_directory.py ran 13/13 passing in 0.50s using Git 2.47.3 and real disposable repositories, including relative, absolute, global, worktree, subdirectory, same default path, foreign hook and selection cases. Python models existing byte-equality removal using synthetic scripts; does not execute Rust CLI. No real user/global hooks configuration modified. cargo/rustc absent; git ls-remote failed DNS (128).
- Commit 10f7c674c9fd9c797d7bacdf7be35eb5471027ef (one ahead, zero behind 8def16d) adds own_hooks_dir based on absolute --git-common-dir, keeps active hooks_dir semantics unchanged, uninstalls only repository-owned scripts, advises manual cleanup for differing custom path; adds native CLI integration test for local relative/absolute and isolated global paths, selection, stale scripts. Linked worktree/subdirectory coverage only local modeled Git tests. Three paths changed src/git.rs, src/hooks.rs, tests/hooks.rs. Base branch validation/167-base-8def16d and head validation/167-uninstall-own-hooks; fork draft https://github.com/dumm5141-ui/cli/pull/2 opened, not intended for merge. Native Checks run https://github.com/dumm5141-ui/cli/actions/runs/47488720570 exact SHA, in_progress, jobs check 145576300949 and windows 145576301178 in progress. No green claim, no upstream PR. Recheck exact run, inspect failures if any, re-review patch and competing work before upstream submission. No workflow, dependencies, secrets or implementation automation changes.

- First native run 47488720570: Ubuntu check failed at cargo fmt --check (job 145576300949), clippy/test/deny skipped; Windows build in progress at last job read. Retrieved actual formatter logs: three method-chain formatting differences in tests/hooks.rs. Applied exactly the three emitted changes in formatting-only commit 89868371caae3527e86f92ce4fd27b3490510f17; non-force expected-head update succeeded and fork draft #2 now points to that head. Latest exact-head workflow lookup returned zero runs immediately after push. No native pass claimed. Next gate is actual CI for 89868371, not the earlier SHA. No upstream submission.
