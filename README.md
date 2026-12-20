# BuJo Warrior

**WoW Forever · ForeverAuras · v1.3.8 beta**

[Open the latest import](https://raw.githubusercontent.com/M36Y/BuJo-Warrior/main/BuJo-Warrior.txt) · [Changes](CHANGELOG.md) · [Report a bug](https://github.com/M36Y/BuJo-Warrior/issues/new)

BuJo Warrior shows PvE rotation prompts for dual-wield Fury and Arms. It also tracks rage, melee swings, cooldowns and debuffs. Arms needs more live testing. The pack does not include a full Protection rotation.

## Install or update

1. Back up your existing group if you have customized it.
2. Open the latest import above. Copy the entire line, including the `!WA:2!` prefix.
3. In WoW Forever, open ForeverAuras with `/wa`, select **Import** and paste the string.
4. Review the import and choose **Update** if you already have the group. Check for duplicate groups before testing.

Bookmark the latest import link. It stays the same when a new version is published. Updates require a fresh import in game. [Versioned copies](versions/) are available for rollback.

## What to test

- **Fury** · Check Whirlwind, Bloodthirst and Execute on single targets and packs. Switch from a low-health target to a healthy one and check that Execute disappears. The main Rend icon has the lowest priority. The separate small reminder has been removed. Watch for Hamstring above 85 rage when both main abilities are on cooldown.
- **Arms** · Learning Mortal Strike selects Arms. Check stance prompts, Overpower, Rend, Slam and Execute.
- **Rage** · Check the Berserker Rage prompt with and without Improved Berserker Rage.
- **Target changes** · Enemy counts depend on visible nameplates and available range information. The Arms Rend timer resets when you switch targets. Bleed-immune enemies may still trigger a Rend prompt.

## Feedback

Open an issue with your pack version, ForeverAuras version, talents, stance, target name, enemy count and rage. Include what you expected and what appeared. For Lua errors, attach the full error after removing private information.

## Credits

The swing display uses Vivianus-Power’s Vivi-Pow - Swing and Vivi-Pow - Swing Segments.
