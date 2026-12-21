# Claude-Code-Game-Studios adaptation audit

## Source snapshot

- Reviewed from the upstream repository snapshot listed below; no private local source path is required.
- Upstream: `https://github.com/Donchitos/Claude-Code-Game-Studios.git`
- Reviewed commit: `7d08e396e354a3601b706109b072f4573fe0007b`
- Commit date: `2026-03-09T12:51:21+11:00`
- License: MIT, copyright 2026 Donchitos

## Adapted patterns

The Roblox suite paraphrases and specializes these useful ideas:

- implementable design documents with rules, formulas, edge cases, dependencies, tuning knobs, and acceptance criteria;
- system enumeration, dependency ordering, risk mapping, and MVP/vertical-slice scope;
- hypothesis-driven prototypes with explicit evidence and prototype/production separation;
- structured playtest charters, reproducible findings, severity, and regression cases;
- asset naming/reference/orphan/placeholder audits;
- combat, economy, progression, and loot modeling;
- localization and accessibility checks during UI/device QA;
- evidence-backed release gates and go/no-go decisions.

## Deliberately not copied

- Claude-specific slash-command, hook, status-line, and 48-subagent orchestration;
- mandatory approval before every file write, which conflicts with Codex task authorization and autonomy rules;
- Unity, Unreal, Godot, desktop-store, console-certification, binary-build, and generic engine assumptions;
- arbitrary fixed file formats, dimensions, frame budgets, soak durations, and percentage thresholds;
- generic security advice that does not map to Roblox service ownership and platform-managed transport;
- universal English-source-locale, WCAG-compliance, screen-reader, RTL, or input-support claims without current Roblox/project evidence;
- instructions to treat prototype shortcuts, generic templates, or checklist completion as production proof.

## Roblox adaptations

All imported concepts are rewritten around:

- Roblox Studio MCP inspection and Play-mode evidence;
- server-authoritative remotes, rewards, purchases, and persistence;
- DataStore failure/concurrency/migration behavior;
- Creator Store and asset owner/provenance boundaries;
- Roblox monetization, age, privacy, random-item, trading, and publishing policy verification;
- touch/gamepad/desktop device behavior;
- separation of repository, live Studio, and Creator Dashboard evidence.

Do not use the source repository as current Roblox documentation. Verify unstable platform facts with `$roblox-docs`.
