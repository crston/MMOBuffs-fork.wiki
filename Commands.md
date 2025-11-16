📘 Overview

MMOBuffs provides several commands for managing effects, applying buffs, editing stacks, modifying duration, and reloading configuration files.

All commands use one of the following aliases:

/mmobuff
/mmobuffs
/buff
/buffs


The command structure is:

/mmobuff <action> <arguments>


Where <action> is one of:

give

permanent

clear

list

stack

time

reload

This page documents every action, argument, and example usage — including on-the-fly stat buffing (Fork-only) and the silent flag -s.

🟦 /mmobuff give — Apply a Temporary Effect

Applies a temporary effect to a player.

MMOBuffs supports two kinds of give:

1) Give an effect defined in effects.yml
/mmobuff give <player> <effect-id> <duration> [-s]


Example:

/mmobuff give Varus strong 10s
/mmobuff give Varus speedy 5s -s


<duration> supports:

10s — seconds

2m — minutes

100t — ticks (1 tick = 1/20 sec)

2) Give an on-the-fly stat buff (Fork Only)

(No need to define anything in effects.yml)

/mmobuff give <player> <stat-key> <duration> <operation> <value> [<operation> <value> ...] [-s]

Supported operations:

ADD

MULTIPLY

SET

Examples:

/mmobuff give Varus attack_damage 1 ADD 10
/mmobuff give Varus movement_speed 10s ADD 10% MULTIPLY 1.2
/mmobuff give crston amulet1 1 ADD 10 -s

Notes:

On-the-fly buffs are temporary only.

<stat-key> can be any MythicLib or AureliumSkills stat.

Multiple operations can be chained.

🟥 /mmobuff permanent — Apply a Permanent Effect

Grants a permanent effect.
Works with both effects.yml effects and on-the-fly stats.

1) Permanent effect from effects.yml
/mmobuff permanent <player> <effect-id> [-s]


Example:

/mmobuff permanent Varus strong
/mmobuff permanent Varus damage -s

2) Permanent on-the-fly stat buff (Fork-only)
/mmobuff permanent <player> <stat-key> <operation> <value> [<operation> <value> ...] [-s]


Example:

/mmobuff permanent Varus attack_damage ADD 5
/mmobuff permanent Varus movement_speed MULTIPLY 1.3 -s


Permanent effects persist across:

relogs

world changes

server switches (if synced)