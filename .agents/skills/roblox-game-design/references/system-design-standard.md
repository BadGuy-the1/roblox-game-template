# Roblox system design standard

Use these sections for a new system design and as the review rubric for an existing one. Adapt headings to established project conventions instead of creating a parallel format.

## Identity and scope

- Title, status, owner, last-updated date, and related source documents.
- One-paragraph overview.
- Player fantasy and intended emotional result.
- Supported player count, devices, inputs, and session context.
- In-scope and explicitly out-of-scope behavior.
- Pillars supported and anti-pillars protected.

## Rules and state

- Numbered core rules with no hidden ordering assumptions.
- States, entry conditions, exit conditions, legal transitions, and invalid transitions.
- Preconditions, cooldowns, priority rules, cancellation, interruption, and simultaneous-action behavior.
- Lifecycle behavior for join, spawn, death, reset, disconnect, reconnect, teleport, shutdown, and version mismatch where relevant.

Suggested state table:

| State | Enter when | Valid actions | Exit when | Failure/interruption behavior |
| --- | --- | --- | --- | --- |

## Data and authority

- Client, server, and shared responsibilities.
- Remote request/response/event contracts and validation rules.
- Server-authoritative outcomes and idempotency keys where needed.
- Persistent fields, default semantics, load-failure behavior, session ownership, schema version, and migration.
- Replication audience and whether each datum is public, owner-only, server-only, or ephemeral.

## Formulas and tuning

For each formula, define:

- equation and evaluation order;
- variable type, unit, source, valid range, and default;
- clamp, rounding, overflow, and zero/negative behavior;
- representative input/output examples;
- safe tuning range and expected effect at both extremes.

Do not bury balance values in prose. Identify a versioned source of truth that the server can validate.

## Dependencies and integrations

| System | Direction | Data/events exchanged | Owner | Failure behavior |
| --- | --- | --- | --- | --- |

Check both directions: a system can depend on inventory while inventory also needs new serialization or UI rules. Record circular dependencies and the contract that breaks each cycle.

## Presentation and inclusion

- UI information hierarchy and update triggers.
- Touch, keyboard/mouse, and gamepad flows.
- Responsive layout and safe-area expectations.
- Localization keys, variables, expansion, and text embedded in art.
- Color-independent cues, reduced-motion behavior, captions/visual sound cues where relevant.
- Audio, VFX, animation, camera, and haptic feedback events.
- Asset provenance and moderation/ownership requirements.

## Operations, policy, and abuse

- Exploit and abuse cases with server checks.
- Monetization, trading, random rewards, age-sensitive content, and policy questions requiring current verification.
- Analytics events, their decision purpose, fields, retention sensitivity, and privacy boundary.
- Live configuration, rollout, rollback, version skew, monitoring, and support diagnostics.

## Acceptance criteria

Criteria must be observable and testable. Cover:

- happy path;
- boundary and invalid input;
- interruption and concurrency;
- reconnect/persistence where relevant;
- client/server trust boundary;
- representative devices and inputs;
- performance budget derived from project evidence;
- accessibility/localization behavior;
- rollback or failure fallback.

## Review verdict

Use:

- `READY`: rules are complete, consistent, implementable, and testable.
- `READY WITH CONCERNS`: implementation can proceed with named non-blocking risks.
- `NEEDS REVISION`: one or more blockers would force implementation guesses or unsafe behavior.
