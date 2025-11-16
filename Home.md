📘 What is MMOBuffs?

MMOBuffs is a high-performance, fully customizable player status effect system for Minecraft servers.
It allows servers to create advanced buff/debuff mechanics through simple configuration files.

MMOBuffs supports:

Stacking behavior

Timed or permanent effects

Stat modifiers (MythicLib, AureliumSkills, etc.)

Icons via custom fonts

BossBar, ActionBar, and other UI displays

PlaceholderAPI integration

Event-based triggers (attack, hurt, combat)

Dynamic “on-the-fly” stat buffs (Fork only)

Effects are defined in effects.yml:

strong:
  display-name: "Strong"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
    mythiclib:max_health: 2

🚀 Key Features
✔ Fully Custom Buff System

Define any effect you want: stats, icons, duration, text, stacking rules, triggers, and more.

✔ MythicLib / AureliumSkills Integration

Effects modify real attributes: damage, health, crit chance, movement speed, strength, and more.

✔ Multiple Stack Behaviors

Choose how effects accumulate:

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

✔ Permanent & Temporary Effects

Apply effects through commands, scripts, plugins, or YAML.

✔ BossBar / ActionBar Display

Effects can be shown using glyph-based icons and custom UI.

✔ On-the-Fly Stat Buffs (Fork Only)

Create stat buffs without defining them in YAML:

/mmobuff give Varus attack_damage 5 ADD 10 -s

✔ PlaceholderAPI Support

Use effects in scoreboards, HUDs, menus, and more.

📦 File Structure

After running MMOBuffs, your plugin folder looks like:

/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/        # (Fork or compatible addons)

config.yml — Global settings

Font, UI, stat handler, sorting

effects.yml — Effect definitions

Stats, stacks, icons, triggers

lang/ — Messages
fonts/ — Custom font JSON files (glyph icons)
data/ — Persistent effects (Fork)
📄 Wiki Index

This wiki is divided into multiple detailed pages:

Home (Overview) ← You are here

General introduction to MMOBuffs.

effects.yml — Effect Definitions

Full syntax for creating buffs: names, stacks, stats, icons, triggers, etc.

config.yml — Global Settings

Resource pack, font, UI settings, stat handler rules.

Stack Types

Explains all types:

NORMAL

CASCADING

TIMESTACK

ATTACK

HURT

COMBAT

Commands

All available commands and flags:

give

permanent

clear

list

stack

time

reload

-s (silent)

Stats & Handlers

How stat keys work (MythicLib, AureliumSkills), value types, percentages.

Resource Pack / Icons System

How <icon> works, how to set up custom fonts, glyph usage.

PlaceholderAPI

List of all buff placeholders: duration, stacks, icons, lists, active checks.

Permanent Effects

How permanent effects work, how to add/remove/store them.

Developer API (Optional)

Java integration, listeners, and custom methods for plugins.