# Dual-wield Fury

[Installation](../README.md) · [Version history](../CHANGELOG.md)

Open **Custom Options** on the individual spell. Use **Fury Return to Berserker** for stance dancing and retained rage. Keep **Fury Priority** enabled. Review your settings after upgrading from 1.7.0.

Set WW and BT windows separately. Toggle the Execute icon on Execute. Adjust the Sunder reminder on Sunder Armor. Configure each swing threshold, dynamic option and rage warning on Heroic Strike or Cleave under 03 Next Swing.

## New in 1.7.7

- Fury Overpower uses the 1.6.0 proc detection and cooldown checks. **Enable OP rage limits** is off by default. Turn it on under **Warrior HUD - Overpower → Custom Options** for separate single-target and AoE limits (below 40 and 30 by default).
- Fury Spearing Strike follows Overpower in Battle Stance only. Set **Spearing Strike: rage <** in its Custom Options. At 75 rage or higher by default, the rotation skips the spell instead of selecting an invisible icon.
- Both prompts require WW and BT to be on cooldown. When a timer is readable, it must exceed the configured window. Hidden timer values alone no longer block a prompt. Hidden rage bypasses the upper limits.
- Moved NO AUTO ATTACK to X 210, Y 90.

Overpower appeared in game on 1.7.6 with limits off and with the single-target limit set to 40. Version 1.7.7 passed simulation checks. Spearing Strike still needs in-game testing.

## Defaults in 1.7.7

| Prompt | Default | Boundary to test |
| --- | --- | --- |
| Overpower on one target | No cap | With limits enabled, 39 qualifies and 40 does not |
| Overpower on multiple targets | No cap | With limits enabled, 29 qualifies and 30 does not. At three or more targets, Battle only. |
| Spearing Strike | Below 75 in Battle | 74 qualifies and 75 does not |
| Heroic Strike | Above 65 rage | Starts at 66 |
| Cleave | Above 60 rage | Starts at 61 |
| Hamstring | Above 85 rage | Starts at 86 regardless of target count, WW or BT |
| Rage warning | At least 90 rage | Next-swing prompt glows at 90 |
| WW and BT cooldowns | More than 1.5 seconds for OP and Spearing Strike when readable | Both must have time for a stance swap |
| Overpower proc | More than 1.5 seconds left | Hidden during the last 1.5 seconds |
| Sunder Armor | Refresh at 5 seconds or less | Below five stacks the reminder can appear earlier |

## Rotation

- Above 20% target health, Whirlwind and Bloodthirst take priority. Switch to Battle for Overpower only. The prompt disappears after use or while Overpower is on cooldown.
- Use learned Spearing Strike in Battle when there is time before the next primary attack. Optional Rend is a single-target Battle filler below 75 rage. It is off by default.
- During Execute, the main icon shows Execute on one target. On packs, a usable Whirlwind can take priority. Cleave remains separate. No Battle swap is recommended.
- The racial icon beside Death Wish tracks Eureka!, Elune's Light, Blood Fury or Berserking when learned.

## Experimental options

All experimental options start disabled.

- **Dynamic HS / Cleave** can lower the spending threshold outside Execute when both primary cooldowns exceed 1.5 seconds. It reserves 30 rage after the estimated cost.
- **Death Wish timing** estimates remaining fight time from target health loss after five seconds. It suggests use with at least 210 seconds or at most 30 seconds remaining, during Execute or on packs. Target changes, healing and immunity affect this estimate.

## In-game checks

Try one target and then two. Check the boundaries above, switch from a low-health target to a healthy one and confirm that Execute clears. Test Berserker Rage with and without Improved Berserker Rage.

Enemy counts depend on visible nameplates and range information. When rage is protected, native checks use fixed thresholds above 65 for HS and 60 for Cleave. Queued attacks still show. A missing cooldown status can suppress stance prompts. If target health is hidden and rage is low, the gray Execute reminder may be missing.
