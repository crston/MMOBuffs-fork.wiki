MMOBuffs — Unofficial Wiki (Overview)

Welcome to the unofficial documentation for MMOBuffs and its modern 1.21+ Fork.
The original official documentation no longer exists, so this Wiki fully restores every feature, command, and configuration.

📘 What is MMOBuffs?

MMOBuffs is a high-performance, customizable status effect system for Minecraft servers.

It allows you to create:

Stacking buffs & debuffs

Timed or permanent effects

Stat modifiers (MythicLib, AureliumSkills, custom stats)

Icon-based visual effects via custom fonts

BossBar, ActionBar, and UI displays

Event-triggered effects (attack, hurt, combat)

On-the-fly stat buffs (in the Fork version)

Effects are defined in simple YAML (effects.yml):

strong:
  display-name: "Strong"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
    mythiclib:max_health: 2

🚀 Key Features
✔ Fully Custom Buff System

Define stats, icons, text formatting, stacking rules, triggers, and more.

✔ MythicLib / AureliumSkills Integration

Applies buffs directly into attribute systems (damage, speed, strength, defense, health, etc.).

✔ Multiple Stack Behaviors

Supports six official stack types:

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

✔ Permanent & Temporary Effects

Effects can be applied through commands, events, or configuration.

✔ BossBar / ActionBar UI

Clean effect visualization using custom glyph icons.

✔ On-the-Fly Stat Buffs (Fork Only)

Create and apply buffs instantly without writing YAML:

/mmobuff give Varus attack_damage 5 ADD 10 -s

✔ PlaceholderAPI Support

Placeholders for duration, stacks, icon rendering, lists, and more.

📦 File Structure

After installing MMOBuffs, you will see:

/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/        # Fork-only or additional addons


config.yml → Global settings
effects.yml → All effect definitions
lang/ → Language files
fonts/ → Custom font JSON
data/ → Permanent effect storage (Fork)

📄 Wiki Index

This Wiki is divided into multiple pages:

1. Home (Overview)

General introduction to MMOBuffs. (You are here)

2. effects.yml — Effect Definitions

Full syntax for:

display-name

description

stacks

stack-type

stats

icon

display rules

3. config.yml — Global Settings

Explains:

Resource pack

Font

BossBar

Sorting

Duration formatting

Stat handler default

4. Stack Types

Detailed documentation of all official stack types:

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

5. Commands

Details:

/mmobuff give

/mmobuff permanent

/mmobuff clear

/mmobuff list

/mmobuff stack

/mmobuff time

/mmobuff reload

-s silent flag

On-the-fly stat buff syntax

6. Stats & Handlers

Explains:

MythicLib stat keys

AureliumSkills stat keys

Value types (%, flat, multiplier)

Default handler behavior

7. Resource Pack / Icon System

Covers:

\uE000 private unicode glyphs

Creating custom icons

Adding font providers

How <icon> works

8. PlaceholderAPI Support

Lists all placeholders for:

duration

stacks

status

icons

effect lists

9. Permanent Effects

Explains:

Permanent effect storage

How to apply

How to remove

Persistence rules

10. Developer API (Optional)

Listeners, integration points, and programming examples.