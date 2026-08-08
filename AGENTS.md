## Project rules (Car Testing)

- **4-tick function cooldown**: a Housing function cannot run for the same
  player more than once every 4 ticks — repeat calls during cooldown are
  *silently skipped* (see `.htsw/housing/functions.md`). The Runner cycle
  executes on 5 consecutive ticks, which is why every per-tick function
  exists as 5 near-identical siblings (`force_accel`+`FA2-5`,
  `apply_acceleration`+`AA2-5`, `CDI2-5`, `DCW2-5`, `Ramp1-5`,
  `hud_tick`+`HT2-5`). NEVER factor per-tick logic into a single shared
  helper function called from multiple siblings or called repeatedly by
  Runner — it will silently skip most invocations. Once-per-cycle helpers
  (e.g. `crash_check`) are fine.
- **Sibling invariant**: family members must stay identical except their
  sibling `function` calls and the spark wool colors in the FA files. Any
  edit to one member applies to all 5. (Exception: the base
  `calculate_drive_input` additionally calls `crash_check` once per cycle.)
- **Limits**: max 25 Conditional actions per function; `htsw check` catches
  violations.
- **Version handshake**: `set_constants` writes `car/ver` and `Runner`
  checks it — the two numbers must be bumped together, or `set_constants`
  re-runs every cycle and zeroes the car's velocity (feels like the car
  "lurching" and never accelerating).

<!-- htsw:guides START -->
## HTSW + Housing docs

These docs are managed by `htsw-docs sync`.

Before working on any HTSW or Housing task, read the relevant documentation
linked below and use it as the source of truth.

Use the Housing concept docs for game behavior, the HTSW reference for syntax
and formats, and the agent workflows for validation and live imports.

### Overview

Hypixel Housing is a gamemode on the Hypixel Network. Each player is given a
 plot to build on, expand, create games, and more. Almost anything is possible!
 Player's can also visit other people's houses and see what creations they've
 made.

The basis of Hypixel Housing are player houses. Players can create houses and
 open them to the public for others to join.

Hypixel Housing allows clients of both 1.8.9 and 1.21 to join. Internally, the
 servers run a heavily modified version of the 1.8.9 Minecraft server software.
 This means that most features of newer Minecraft versions are inaccessible in
 Housing.

HTSW is a near zero-abstraction framework and collection of formats for
 representing Housing entities as text. It consists of two main formats:
 `import.json` and HTSL.

HTSL (Housing Text Scripting Language) is the markup language used by HTSW to
 represent Housing actions in a textual format.

### Documentation

#### Housing concepts

- Actions and action containers: `.htsw/housing/actions.md`
- Conditions: `.htsw/housing/conditions.md`
- Functions: `.htsw/housing/functions.md`
- Houses: `.htsw/housing/house.md`
- Regions: `.htsw/housing/regions.md`
- Systems: `.htsw/housing/systems.md`
- Variables: `.htsw/housing/variables.md`

#### HTSW reference

- Importables: `.htsw/htsw/importables.md`
- Tooling and CLI: `.htsw/htsw/tooling.md`
- Basic syntax: `.htsw/htsw/htsl/basic-syntax.md`
- Actions: `.htsw/htsw/htsl/actions.md`
- Conditions: `.htsw/htsw/htsl/conditions.md`
- Vanilla item names: `.htsw/htsw/vanilla-item-names.md`

#### Agent workflows

Read these workflows before writing code.
- Project structure and validation: `.htsw/agents/htsw-project-structure.md`
- Live import queue: `.htsw/agents/htsw-import-queue.md`
- Writing import-efficient HTSL: `.htsw/agents/writing-import-efficient-htsl.md`
- Common Housing patterns: `.htsw/agents/list-of-common-patterns.md`

#### Essential commands

- Validate the entry `import.json` or `*.import.json` with `htsw check`.
- Use `htsw run` for local simulation.
- Follow the live import queue guide when in-game tools are available.
<!-- htsw:guides END -->
