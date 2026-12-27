# Warrior HUD by BuJo

**WoW Forever · ForeverAuras · v1.7.7**

[Copy from Wago](https://wago.io/pOooYNi-x) · [Open the import string](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt) · [Changelog](CHANGELOG.md) · [Previous versions](versions/README.md)

Warrior HUD suggests your next attack and tracks rage, both weapon swings, cooldowns and debuffs.

| Build | Status | Guide |
| --- | --- | --- |
| Dual-wield Fury | Beta | [Rotation and Custom Options](docs/fury.md) |
| Arms | Alpha | [Arms testing](docs/arms-and-tanking.md#arms) |
| Protection and Fury Prot | Alpha | [Tank priorities](docs/arms-and-tanking.md#tank-priorities) |

- The group and every child load only on Warriors in WoW Forever.
- Victory Rush appears beside Battle Shout, above the racial icon, when usable with a valid target and ready. It does not change rotation priority.
- **BuJo - No Auto Attack** shows **NO AUTO ATTACK** in combat when the main-hand swing timer is stopped. Disable it in its own Custom Options. Enabled by default for all Warrior builds.
- Hamstring retains the tested 1.7.2 behavior above 85 rage by default, independent of WW and BT.

## What's new in 1.7.7

- Fury Overpower uses the 1.6.0 proc detection and cooldown checks. **Enable OP rage limits** is off by default. Turn it on under **Warrior HUD - Overpower → Custom Options** for separate single-target and AoE limits (below 40 and 30 by default).
- Fury Spearing Strike follows Overpower in Battle Stance only. Set **Spearing Strike: rage <** in its Custom Options. At 75 rage or higher by default, the rotation skips the spell instead of selecting an invisible icon.
- Both prompts require WW and BT to be on cooldown. When a timer is readable, it must exceed the configured window. Hidden timer values alone no longer block a prompt. Hidden rage bypasses the upper limits.
- Moved NO AUTO ATTACK to X 210, Y 90.

Overpower appeared in game on 1.7.6 with limits off and with the single-target limit set to 40. Version 1.7.7 passed simulation checks. Spearing Strike still needs in-game testing.

Back up your current group before updating.

## Install or update

1. Copy the full [import string](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt), including `!WA:2!`.
2. In WoW Forever, open `/wa`, choose **Import** and paste the string.
3. For an existing installation, review the changes and choose **Update**. Check **Remove Obsolete Auras** to clear outdated icons, arcs and keybind labels.
4. Keep one **Warrior HUD** group active. Disable **Swing & Rage TEST** if installed.

Upgrading from **BuJo Warrior**? The group name changed and the original aura IDs were retained. Bookmark [Warrior-HUD.txt](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt) for future updates.

## Configure Fury

Open **Custom Options** on the individual spell. Use **Fury Return to Berserker** for stance dancing and retained rage. Keep **Fury Priority** enabled. Review your settings after upgrading from 1.7.0. Rend and experimental options start disabled.

[View thresholds and test cases](docs/fury.md) · [Report a bug](https://github.com/M36Y/Warrior-HUD/issues/new)
