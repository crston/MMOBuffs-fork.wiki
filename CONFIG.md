📘 Overview

config.yml defines global behavior for MMOBuffs, including:

Resource pack and font settings

BossBar UI configuration

Sorting rules

Stat handler defaults

Duration formatting

Versioning

This page explains every option in the default file.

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


Below is a detailed explanation of each field.

🎨 Resource Pack Settings
resource-pack:
  enabled: true
  font: "mmobuffs:default"

enabled

true → forces the plugin to load glyphs (icons) from a custom font

Required for <icon> rendering in effect displays

Set false if you do not use glyph-based icons

font

Name of the font used for MMOBuffs glyphs.

Must match the font declared in the server resource pack:

assets/mmobuffs/font/default.json


Example glyphs:

\uE021
\uE025
\uE040

📊 Boss Bar Display
bossbar-display:
  enabled: true
  update-ticks: 20
  display-when-empty: false
  effect-separator: " "
  color: "white"
  overlay: "progress"
  value: 0

enabled

Enables the BossBar UI for buffs.

update-ticks

How often the BossBar updates.

20 ticks = 1 second

Smaller values = smoother animation but more CPU usage

display-when-empty

false: hide the BossBar when no effects are active

true: always show it

effect-separator

The text placed between effect displays in the BossBar.

Examples:

" "     -> normal spacing
" | "   -> line divider
" • "   -> bullet style

color

BossBar color. Valid values:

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
Most servers keep this at 0.

🧮 Stat Handler Settings
stat-handler:
  default: mythiclib


Defines the handler used when no handler prefix is given in effects.yml.

Example:

stats:
  attack_damage: 3


This becomes:

mythiclib:attack_damage: 3

Supported handlers:

mythiclib (recommended)

aureliumskills

🔢 Sorting Rules
sorting:
  duration-ascending: true


Determines how effects are sorted when displayed in the UI.

duration-ascending: true

Shortest remaining duration appears first

Longest duration appears last

Useful for “timed effect bars”.

⏱ Duration Display Format
shorten-duration-display: true


If true, duration uses a shortened format:

1m30s

45s

2m

If false, plugin may use longer formats like:

1:30

0:45

2:00

🔐 Version Control
config-version: 3


Used internally to detect outdated configs.
Do not modify this unless the plugin specifically requires it.

✔ Summary

This file controls:

UI style

Font and icon rendering

BossBar

Stat processing

Sorting rules

Display formatting

Most servers only need to modify:

resource-pack

bossbar colors and overlays

stat-handler default

Everything else works well at defaults.