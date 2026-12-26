# Dual-wield Fury

[Installation](../README.md) · [Version history](../CHANGELOG.md)

Open **Custom Options** on the individual spell. Use **Fury Return to Berserker** for stance dancing and retained rage. Keep **Fury Priority** enabled. Review your settings after upgrading from 1.7.0.

Set WW and BT windows separately. Toggle the Execute icon on Execute. Adjust the Sunder reminder on Sunder Armor. Configure each swing threshold, dynamic option and rage warning on Heroic Strike or Cleave under 03 Next Swing.

## New in 1.7.3

- The group and every child load only on Warriors in WoW Forever.
- Victory Rush appears beside Battle Shout, above the racial icon, when usable with a valid target and ready. It does not change rotation priority.
- **BuJo - No Auto Attack** shows **NO AUTO ATTACK** in combat when the main-hand swing timer is stopped. Disable it in its own Custom Options. Enabled by default for all Warrior builds.
- Hamstring retains the tested 1.7.2 behavior above 85 rage by default, independent of WW and BT.

Import and simulated trigger checks passed. In-game verification of 1.7.3 is pending.

## Defaults in 1.7.3

| Prompt | Default | Boundary to test |
| --- | --- | --- |
| Overpower on one target | Below 40 rage | 39 qualifies, 40 does not |
| Overpower on two or more targets | Below 30 rage | 29 qualifies, 30 does not |
| Heroic Strike | Above 65 rage | Starts at 66 |
| Cleave | Above 60 rage | Starts at 61 |
| Hamstring | Above 85 rage | Starts at 86 regardless of target count, WW or BT |
| Rage warning | At least 90 rage | Next-swing prompt glows at 90 |
| WW and BT cooldowns | At least 1.5 seconds left on each | Both must have time for a stance swap |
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

Enemy counts depend on visible nameplates and range information. When rage is protected, native checks use fixed thresholds above 65 for HS and 60 for Cleave. Queued attacks still show. Hidden cooldowns can suppress stance prompts. If target health is hidden and rage is low, the gray Execute reminder may be missing.
