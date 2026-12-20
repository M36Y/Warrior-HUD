# Warrior HUD by BuJo

**WoW Forever · ForeverAuras · v1.3.9 beta**

[Open the latest import](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt) · [Changes](CHANGELOG.md) · [Report a bug](https://github.com/M36Y/Warrior-HUD/issues/new)

Warrior HUD shows PvE rotation prompts for dual-wield Fury and Arms. It also tracks rage, melee swings, cooldowns and debuffs. Arms needs more live testing. The pack does not include a full Protection rotation.

## Install or update

Upgrading from **BuJo Warrior**? The main group is now **Warrior HUD**. This rename keeps the same aura UIDs and rotation logic. Choose **Update** for your existing group if offered. Avoid running two copies.

1. Back up your existing group if you have customized it.
2. Open the latest import above. Copy the entire line, including the `!WA:2!` prefix.
3. In WoW Forever, open ForeverAuras with `/wa`, select **Import** and paste the string.
4. Review the import and choose **Update** if you already have the group. Check for duplicate groups before testing.

Bookmark the latest import link. It stays the same when a new version is published. Updates require a fresh import in game. [Versioned copies](versions/) are available for rollback.

## Beta test · Fury at 20% target health or less

| Priority | One target | Two or more enemies in melee range |
| --- | --- | --- |
| 1 | Execute if usable | Whirlwind if usable |
| 2 | Overpower proc | Execute if usable |
| 3 | Spearing Strike if usable | Overpower proc |
| 4 | Gray Execute reminder | Spearing Strike if usable |
| 5 | | Gray Execute reminder |

Check that Bloodthirst stays hidden in this phase and Cleave keeps its separate next-swing prompt. Try with and without Improved Execute. Watch for the gray icon at 50% opacity to light up when Execute becomes usable.

If the game hides target health and you lack rage, the reminder may be missing. Please [report what you see](https://github.com/M36Y/Warrior-HUD/issues/new) with your rage, target health, talent ranks and nearby enemy count.

## Other checks

- **Fury** · Check Whirlwind, Bloodthirst and Execute on single targets and packs. Switch from a low-health target to a healthy one and check that Execute disappears. The main Rend icon has the lowest priority. The separate small reminder has been removed. Watch for Hamstring above 85 rage when both main abilities are on cooldown.
- **Arms** · Learning Mortal Strike selects Arms. Check stance prompts, Overpower, Rend, Slam and Execute.
- **Rage** · Check the Berserker Rage prompt with and without Improved Berserker Rage.
- **Target changes** · Enemy counts depend on visible nameplates and available range information. The Arms Rend timer resets when you switch targets. Bleed-immune enemies may still trigger a Rend prompt.

## Feedback

Open an issue with your pack version, ForeverAuras version, talents, stance, target name, enemy count and rage. Include what you expected and what appeared. For Lua errors, attach the full error after removing private information.

## Credits

The swing display uses Vivianus-Power’s Vivi-Pow - Swing and Vivi-Pow - Swing Segments.
