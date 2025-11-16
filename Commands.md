📘 Overview

MMOBuffs provides several commands for applying effects, giving temporary or permanent buffs, editing stacks, modifying remaining time, and reloading configurations.

All commands support the following aliases:

/mmobuff
/mmobuffs
/buff
/buffs


General command format:

/mmobuff <action>


Where action is one of:

give

permanent

clear

list

stack

time

reload

This page explains each action, its arguments, and example usage — including on-the-fly stat buffs (Fork-only) and the silent flag -s.

🟦 /mmobuff give — Apply a Temporary Effect

Applies a temporary effect to a player.

MMOBuffs supports two types of give:

1) Give an effect defined in effects.yml
/mmobuff give <player> <effect-id> <duration> [-s]

Examples
/mmobuff give Varus strong 10s
/mmobuff give Varus speedy 5s -s


Duration formats supported:

10s — seconds

2m — minutes

100t — ticks (1 tick = 1/20 sec)

2) Give an on-the-fly stat buff (Fork Only)

No configuration required.
You can apply stat buffs instantly without defining YAML.

/mmobuff give <player> <stat-key> <duration> <operation> <value> [<operation> <value> ...] [-s]

Supported operations

ADD

MULTIPLY

SET

Examples
/mmobuff give Varus attack_damage 1 ADD 10
/mmobuff give Varus movement_speed 10s ADD 10% MULTIPLY 1.2
/mmobuff give crston amulet1 1 ADD 10 -s

Notes

On-the-fly buffs are temporary only.

<stat-key> can be any MythicLib or AureliumSkills stat.

Multiple operations may be chained.

🟥 /mmobuff permanent — Apply a Permanent Effect

Grants a permanent effect.
Works with both effects.yml effects and on-the-fly stat buffs.

Permanent effect defined in effects.yml
/mmobuff permanent <player> <effect-id> [-s]

Examples
/mmobuff permanent Varus strong
/mmobuff permanent Varus damage -s

Permanent on-the-fly stat buff (Fork Only)
/mmobuff permanent <player> <stat-key> <operation> <value> [<operation> <value> ...] [-s]

Examples
/mmobuff permanent Varus attack_damage ADD 5
/mmobuff permanent Varus movement_speed MULTIPLY 1.3 -s

Permanent effects persist across:

player relogs

world changes

server switches (if sync is enabled)