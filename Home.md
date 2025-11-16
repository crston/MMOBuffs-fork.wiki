📘 What is MMOBuffs?

MMOBuffs is a high-performance, fully customizable buff & debuff system for Minecraft servers.

It provides:

✔ Stackable effects

✔ Temporary or permanent buffs

✔ Stat modifiers (MythicLib, AureliumSkills, custom stats)

✔ Custom icon rendering via resource-pack fonts

✔ BossBar / ActionBar UI

✔ PlaceholderAPI support

✔ Event-based triggers (attack, hurt, combat)

✔ On-the-fly stat buffs (Fork version)

Effects are defined in YAML (effects.yml):

strong:
  display-name: "Strong"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
    mythiclib:max_health: 2

🚀 Key Features
✔ Fully Custom Buff System

Create effects with stats, icons, formatting, triggers, stacks, and durations.

✔ MythicLib / AureliumSkills Integration

All stats interact directly with attribute systems (damage, defense, HP, speed, etc.).

✔ Six Official Stack Behaviors

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

✔ Permanent & Temporary Effects

Effects can persist across relog, world changes, or server changes (Fork).

✔ Modern UI

Icons rendered using custom glyphs in a resource pack.

✔ On-the-Fly Stat Buffs (Fork Only)
/mmobuff give Varus attack_damage 5 ADD 10 -s

✔ PlaceholderAPI Support

Display buff icons, duration, stacks, and more in scoreboards & HUDs.

📦 File Structure

After running MMOBuffs:

/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/         # (Fork-only)


config.yml — global settings
effects.yml — effect definitions
lang/ — message configuration
fonts/ — custom font glyphs
data/ — permanent effect storage (Fork)

📄 Wiki Index

The MMOBuffs Wiki is divided into the following pages:

1. Overview (Home)

You're here.

2. effects.yml — Effect Definitions

All effect fields: names, stacks, stats, triggers, display formatting, icons.

3. config.yml — Global Configuration

Resource packs, BossBars, sorting, stat handlers, duration display.

4. Stack Types

Full documentation for: NORMAL, CASCADING, TIMESTACK, ATTACK, HURT, COMBAT.

5. Commands

All actions:

give

permanent

clear

list

stack

time

reload

silent flag -s

6. Stats & Handlers

MythicLib, AureliumSkills, default handler, formatting rules, percentages.

7. Resource Pack / Icon System

How <icon> works, \uE000 glyphs, fonts, custom sprite sheets.

8. PlaceholderAPI Support

Effect duration, stacks, icon, active checks, formatted lists.

9. Permanent Effects

How permanent effects work, persistence, clearing, behavior.

10. Developer API (Optional)

Events, listeners, and Java integration.

✔ Summary

MMOBuffs is a flexible, modern RPG-style buff system with:

Strong integration with popular plugins

Fully customizable effect engine

Clean and powerful UI

Deep extensibility via commands, events, API, and placeholders

This Wiki exists to restore all lost documentation and provide a complete reference.