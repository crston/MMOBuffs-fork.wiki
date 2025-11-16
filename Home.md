📘 What is MMOBuffs?

MMOBuffs is a high-performance player status effect system for Minecraft servers.
It allows you to create custom buffs or debuffs with:

Stacking behavior

Timed or permanent effects

Stat modifiers (MythicLib, AureliumSkills, etc.)

Icons via custom fonts

BossBars, ActionBars, and UI displays

PlaceholderAPI support

Event-based triggers (attack, hurt, combat)

Effects are defined in simple YAML (effects.yml):

strong:
  display-name: "<yellow>Strong"
  max-stacks: 4
  stack-type: NORMAL
  stats:
    mythiclib:defense: 10
    mythiclib:max_health: 2

🚀 Key Features
✔ Fully Custom Buff System

Create effects with stats, icons, prefixes, custom text, stacking rules, and triggers.

✔ MythicLib / AureliumSkills Integration

Apply stat changes directly into the player’s attribute system.

✔ Multiple Stack Behaviors

Supports NORMAL, CASCADING, TIMESTACK, ATTACK, HURT, COMBAT.

✔ Permanent & Temporary Effects

Grant effects via commands, scripts, events, or configs.

✔ BossBar / ActionBar Display

Clean visual UI powered by a custom font or icons.

✔ On-the-Fly Stat Buffs

Special to the MMOBuffs Fork — create buffs without defining them in YAML:

/mmobuff give Varus attack_damage 5 ADD 10 -s

📦 File Structure

After running the plugin, you get:

/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/ (fork or addon)


config.yml — global settings

effects.yml — effect definitions

lang — messages

fonts — resource-pack glyphs

data — persistent player effects (fork)

📄 Wiki Index

MMOBuffs consists of several core systems, each with their own page.

1) Home ← You are here

General overview of the plugin.

2) effects.yml — Effect Definitions

Full syntax including stats, stacking, display, icons, and triggers.

3) config.yml — Global Configuration

Resource packs, bossbars, sorting, stat handler settings.

4) Stack Types

Detailed explanation of:
NORMAL, CASCADING, TIMESTACK, ATTACK, HURT, COMBAT.

5) Commands

All available commands and flags (give, permanent, clear, stack, time, -s, etc.)

6) Stats & Handlers

MythicLib, AureliumSkills, and custom stat key formats.

7) Resource Pack / Icons System

How <icon> works, custom fonts, and glyph usage.

8) PlaceholderAPI

All placeholder formats for MMOBuffs.

9) Permanent Effects

Management, removal, and persistence.

10) Developer API (optional)

Listener hooks and Java integration.