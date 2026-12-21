# Roblox Studio skill adapter pattern

Use this reference only when translating a Roblox-authored `rbx-*` guide into a project-local Codex skill.

## Mapping

| Roblox Studio concept | Codex adaptation |
| --- | --- |
| Studio skill catalog entry | One focused folder under `.agents/skills` |
| `skill` retrieval | Canonical guidance loaded before task actions |
| Studio MCP tools | Exact `mcp__Roblox_Studio__*` tools exposed in the session |
| Large embedded API guide | Compact local fallback reference |
| Studio-only `create_skill` / `edit_skill` | Built-in Codex `$skill-creator` plus filesystem edits |

## Required adapter sections

1. Canonical-guidance retrieval.
2. Tool and state preconditions.
3. Ordered workflow.
4. Cleanup or state-restoration requirements.
5. Evidence-based reporting.
6. A bounded fallback if the MCP guide cannot be loaded.

Do not copy instructions for tools that the current Codex session does not expose. Replace them with supported Codex behavior or state the limitation.
