📘 Overview

effects.yml defines all custom buffs and debuffs that MMOBuffs can apply to players.

Each effect is represented as a top-level YAML key:

strong:
  display-name: "<yellow>Strong"
  description: "Become strong for a bit!"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
  display:
    icon: "\uE040"
    text: "<icon> <duration>"


Effects can have stats, icons, stacking rules, triggers, durations, and display formatting.
This file is the core of MMOBuffs' customization.

🧩 Basic Structure

Each effect follows this general format:

<effect-id>:
  display-name: "<color>Name"
  description: "Text shown in menus or previews"
  max-stacks: <number>
  stack-type: <STACK_TYPE>
  stats:
    <handler>:<stat>: <value>
  display:
    icon: "<glyph>"
    text: "<icon> <duration>"


<effect-id> is the internal identifier used for commands, placeholders, and triggering logic.

✨ Fields Explained
display-name

Name of the effect as shown in lists, UI, or menus.

Supports MiniMessage formatting:

display-name: "<yellow>Strong"

description

Short description or lore for the effect.

description: "Increase defense for a short time."

max-stacks

The maximum number of stacks this effect can reach.

max-stacks: 4


If combined with a stacking stack-type, stats scale accordingly.

stack-type

Determines how stacks behave.

Valid values:

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

For details, see Page 4 — Stack Types.

stack-type: NORMAL

stats

Defines the stat modifications applied by this effect.

Format
<handler>:<stat-name>: <value>


Examples:

stats:
  mythiclib:defense: 10
  mythiclib:max_health: 2
  aureliumskills:strength: 5

Supported Handlers

mythiclib (default)

aureliumskills

If the handler is omitted, the default stat handler defined in config.yml is used.

Accepted Values

Plain numbers: 5, 10, 1.2

Percentages: 10%, -30%

Negative values allowed

display.icon

Represents the icon displayed in Buff UI (BossBar, ActionBar, etc.).

Uses glyphs from the resource pack's custom font:

icon: "\uE040"


Make sure the configured font (from config.yml) includes this codepoint.

display.text

Defines how the effect is shown in the UI.

Supports placeholders:

<icon>

<duration> (formatted time)

<name>

color tags

Example:

text: "<icon> <duration>"


Example with color:

text: "<icon> <red><duration>"

🔥 Full Example Set
Strong Buff
strong:
  display-name: "<yellow>Strong"
  description: "Become strong for a bit!"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
    mythiclib:armor: 1
    mythiclib:max_health: 2
  display:
    icon: "\uE040"
    text: "<icon> <duration>"

Speedy Buff
speedy:
  display-name: "<green>Speedy"
  max-stacks: 1
  stack-type: NORMAL
  stats:
    mythiclib:attack_speed: 50%
    mythiclib:movement_speed: 10%
    mythiclib:attack_damage: -30%
  display:
    icon: "\uE025"
    text: "<icon> <duration>"

Damage Buff
damage:
  display-name: "<red>Damage"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    attack_damage: 3
  display:
    icon: "\uE021"
    text: "<icon> <red><duration>"

🧪 Example — Event-Based Buff
berserk:
  display-name: "<red>Berserk"
  max-stacks: 5
  stack-type: ATTACK
  stats:
    mythiclib:attack_damage: 2
  display:
    icon: "\uE045"
    text: "<icon> <duration>"


Effect strengthens when the player attacks.

🧪 Example — Duration Stack (TIMESTACK)
focus:
  display-name: "<blue>Focus"
  stack-type: TIMESTACK
  stats:
    mythiclib:movement_speed: 10%
  max-stacks: 1
  display:
    icon: "\uE030"
    text: "<icon> <duration>"


Re-applying the effect increases remaining duration instead of stacking stats.

🗂 Additional Notes

Every effect must have a unique <effect-id>.

Stats are applied dynamically and removed cleanly when the effect expires.

If an effect has no max-stacks, it defaults to 1.

Missing stack-type defaults to NORMAL in most builds.

Icons require resource-pack.enabled: true.