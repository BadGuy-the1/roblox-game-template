# Upstream import audit

## Provenance

- Source: `https://github.com/greedychipmunk/agent-skills/tree/main/roblox-game-developer`
- Imported commit: `05817581df4e36792787801169026e6ce9e60388`
- Imported: 2026-07-17
- License: MIT, copyright 2026 Dawson Blackhouse

The original library is preserved in `scripts/`, `resources/`, and `templates/`. Treat it as untrusted reference material until each selected idea is verified against the current project and official Roblox documentation.

## Known hazards

### Helper scripts

- `DataManager.lua`: can replace an existing profile with defaults after a transient load failure, uses non-atomic saves, lacks session ownership, and treats a spawned thread like a disconnectable connection.
- `RemoteManager.lua`: does not make schema validation automatic, does not prove server-only initialization, can duplicate existing remotes, and does not clean per-player limiter state.
- `GameManager.lua`: references remotes that its setup does not create, counts a dictionary with `#`, overlaps player-data lifecycle handlers, and leaves action payload validation to placeholders.
- `UIManager.lua`: mishandles multiple return values in modal creation, calls animation names that are not defined, and contains fixed-size or parenting patterns that require runtime verification.
- `SoundManager.lua`: mixes category keys and values, can create duplicate sound groups, and has pooling, volume, and lifecycle inconsistencies.

Do not insert these modules verbatim. Extract only a relevant pattern, rewrite it for the target architecture, and test it.

### Resource guides

- Asset IDs are unverified and many categories reuse identical IDs. Treat all IDs as placeholders. Use `$roblox-asset-library` to resolve assets through current Studio search, verify creator and rights evidence, inspect inserted contents, and record the chosen ID in the project source of truth.
- Some code samples use unsupported, deprecated, or incorrect patterns, including `getconnections`, assigning `RemoteEvent.FireServer`, `Color3.fromHSV` values outside the documented 0-to-1 hue range, incorrect touching-part lookup, and generic fixed performance budgets.
- Performance and memory targets are examples, not universal limits. Measure the target place and device class with the specialized profiling skills.
- The casino/gambling concept and monetization examples require current policy and age-compliance review before design or implementation.
- Community links, advertising products, platform support, limits, and API behavior can drift. Verify them with `$roblox-docs` or an official Roblox source.

### Templates

Templates contain generic schedules, budgets, prices, devices, KPIs, performance targets, and feature claims. Replace them with project-specific evidence. Never publish unresolved placeholders or represent a template checkbox as completed verification.

## Safe reuse checklist

1. Identify the smallest relevant upstream idea.
2. Verify every Roblox API and current policy claim.
3. Compare the idea with existing project architecture and conventions.
4. Rewrite it rather than copying a manager wholesale.
5. Add contract-focused tests and failure-path checks.
6. Run focused Play-mode integration checks and inspect console output.
7. Use device, performance, or scene evidence when applicable.
8. Document any external IDs, dashboard settings, permissions, or publishing steps that remain unverified.
