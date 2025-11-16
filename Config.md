📘 Overview

config.yml defines the global behavior of MMOBuffs.
It controls:

Resource pack & font settings

BossBar UI configuration

Sorting rules

Stat handler defaults

Duration formatting

Config versioning

This page explains every option included in the default file.

🗂 File Structure

A standard config.yml looks like:

resource-pack:
  enabled: true
  font: "mmobuffs:default"

bossbar-display:
  enabled: true
  update-ticks: 20
  display-when-empty: false
  effect-separator: " "
  color: "white"
  overlay: "progress"
  value: 0

stat-handler:
  default: mythiclib

sorting:
  duration-ascending: true

shorten-duration-display: true

config-version: 3


Below is an explanation of each field.

🎨 Resource Pack Settings
resource-pack:
  enabled: true
  font: "mmobuffs:default"

enabled

true → MMOBuffs loads custom font glyphs.

Required for <icon> rendering.

false → icons will not display properly.

font

Name of the font used for MMOBuffs icons.
Must match:

assets/mmobuffs/font/default.json


Example glyphs:

\uE021
\uE025
\uE040

📊 BossBar Display
bossbar-display:
  enabled: true
  update-ticks: 20
  display-when-empty: false
  effect-separator: " "
  color: "white"
  overlay: "progress"
  value: 0

enabled

Enables or disables the BossBar buff UI.

update-ticks

How often the BossBar refreshes.

20 ticks = 1 second

Lower values update quicker but use more CPU

display-when-empty

false → BossBar hides when no effects are active

true → BossBar stays visible at all times

effect-separator

Character(s) placed between buff icons.

Examples:

" "
" | "
" • "

color

BossBar color:

white, purple, yellow, green, red, blue, pink

overlay

BossBar style:

progress
notched_6
notched_10
notched_12
notched_20

value

Default bar progress (0.0–1.0).
Most servers leave this at 0.

🧮 Stat Handler Settings
stat-handler:
  default: mythiclib


Determines which stat system MMOBuffs uses when no handler is provided.

Example
stats:
  attack_damage: 3


Interpreted as:

mythiclib:attack_damage: 3

Supported handlers

mythiclib (recommended)

aureliumskills

🔢 Sorting Rules
sorting:
  duration-ascending: true


Controls how effects appear in UI lists.

true → shortest remaining time appears first

false → longest duration displays first

Useful for timed HUD displays.

⏱ Duration Display Format
shorten-duration-display: true

If true:

Duration appears in short form:

1m30s
45s
2m

If false:

Longer time formats may be used:

1:30
0:45
2:00

🔐 Version Control
config-version: 3


Used internally to detect outdated configs.
Do not modify this manually.

✔ Summary

config.yml controls:

UI style

Font/icon rendering

BossBar behavior

Stat processing logic

Sorting order

Duration formatting

Most servers only adjust:

resource-pack.enabled

bossbar-display colors

stat-handler.default

Everything else works well at default values.