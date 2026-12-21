# Roblox systems map

Use this format to decompose a concept or large feature without losing hidden platform work.

## Categories

| Category | Typical systems |
| --- | --- |
| Foundation | player lifecycle, input, camera, character controller, shared configuration, clock/state machine |
| Gameplay | interaction, combat, building, tools, AI/NPCs, rounds, objectives, world rules |
| Economy | currencies, inventory, item definitions, rewards, shops, trading, crafting, loot |
| Progression | XP, levels, unlocks, quests, collections, achievements, rebirth/prestige |
| Persistence | profile schema, session ownership, migrations, backup/recovery, teleport continuity |
| Networking/security | remote contracts, replication, validation, rate controls, exploit detection |
| Presentation | HUD, menus, feedback, audio, VFX, animation, camera, tutorials |
| Content/assets | environments, characters, items, asset catalog, localization, moderation |
| Platform/operations | monetization, analytics, live configuration, events, matchmaking/teleports, rollback, support diagnostics |
| Inclusion | device/input support, accessibility, localization, privacy and audience constraints |

Remove categories that do not apply. Add project-specific categories when they improve ownership.

## Enumeration

| System | Category | Explicit or inferred | Player value | Owner | Status |
| --- | --- | --- | --- | --- | --- |

For each inferred system, explain the requirement that implies it. Do not inflate the map with speculative nice-to-haves.

## Dependency layers

1. `Foundation`: no game-specific dependencies.
2. `Core`: required to execute the core loop.
3. `Feature`: differentiated mechanics built on the core.
4. `Presentation`: UI and feedback wrapping implemented behavior.
5. `Operations`: persistence, monetization, analytics, live configuration, and support.
6. `Polish`: accessibility options, content breadth, tuning, and nonessential refinement.

| System | Layer | Depends on | Depended on by | Cycle or bottleneck |
| --- | --- | --- | --- | --- |

Break cycles with a narrow contract, shared data definition, or event boundary. Do not hide a cycle by omitting one direction.

## Priority tiers

- `MVP`: minimum loop needed to answer whether the game is worth pursuing.
- `Vertical slice`: one representative path at target quality.
- `Alpha`: intended mechanical scope, even if content is incomplete.
- `Launch`: player-facing, operational, policy, and recovery requirements needed to publish safely.
- `Later`: explicitly deferred content or capabilities.

Dependencies inherit the earliest tier that needs them. A launch-only polish item must not be mislabeled MVP unless the prototype cannot answer its hypothesis without it.

## Risk map

| System | Risk type | Unknown | Cheapest evidence | Fallback/cut |
| --- | --- | --- | --- | --- |

Risk types include player-value, technical, performance, platform/policy, content, economy, persistence, security, operations, and scope. Prototype high-impact unknowns before building all dependents.

## Recommended order

Sort first by the earliest required tier, then by dependency layer, then by risk-reduction value. Independent systems can proceed in parallel only when their interface contracts are stable.
