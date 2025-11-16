📘 Overview

config.yml controls the global behavior of MMOBuffs, including:

Resource pack & font loading

BossBar appearance

Effect sorting rules

Default stat handler

Duration formatting

Configuration versioning

This page explains each section with code + bullet descriptions.

🗂 File Structure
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

🎨 Resource Pack Settings
resource-pack:
  enabled: true
  font: "mmobuffs:default"


enabled

Enables glyph icons <icon>

true = use custom font from resource pack

false = icons will not render properly

font

The font namespace: must exist at
assets/mmobuffs/font/default.json

Used to display unicode-based icons such as:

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

Turns the BossBar UI on/off

update-ticks

How often to refresh the BossBar

20 = once per second

display-when-empty

false: hide when no effects

true: always visible

effect-separator

Text between effect icons

" " / " | " / " • "

color

white, purple, yellow, green, red, blue, pink

overlay

progress

notched_6, notched_10, notched_12, notched_20

value

BossBar fill percentage (0.0–1.0)

Usually kept at 0

🧮 Stat Handler Settings
stat-handler:
  default: mythiclib


default

Used when no handler is specified in effects.yml

Example:

stats:
  attack_damage: 3


becomes

mythiclib:attack_damage: 3


Supported handlers:

mythiclib

aureliumskills

🔢 Sorting Rules
sorting:
  duration-ascending: true


duration-ascending: true

Effects with the least time remaining appear first

Ideal for HUD / BossBar sorting

⏱ Duration Display Format
shorten-duration-display: true


true:

Short format:

1m30s, 45s, 2m

false:

Traditional format:

1:30, 0:45, 2:00

🔐 Version Control
config-version: 3


Internal version check

Do not change manually

✔ Summary

config.yml governs:

UI appearance

Icon/font system

BossBar behavior

Stat handling

Effect sorting

Duration formatting

Most users only modify:

Resource pack settings

BossBar display

Default stat handler

Everything else works well by default.