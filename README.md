# Warrior HUD by BuJo

**WoW Forever · ForeverAuras · v1.4.1**

> [!WARNING]
> **Arms and Protection (including Fury Prot) are in alpha and have not been tested in game.** Fury remains in beta. Back up your current group before importing.

[Open the latest import](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt) · [Changes](CHANGELOG.md) · [Report a bug](https://github.com/M36Y/Warrior-HUD/issues/new)

Warrior HUD shows PvE rotation prompts for dual-wield Fury, Arms, Protection and Fury Prot. It also tracks rage, melee swings, cooldowns and debuffs.

## Install or update

Upgrading from **BuJo Warrior**? The main group is now **Warrior HUD**. This rename keeps the existing aura UIDs. Choose **Update** for your existing group if offered. Avoid running two copies.

1. Back up your existing group if you have customized it.
2. Open the latest import above. Copy the entire line, including the `!WA:2!` prefix.
3. In WoW Forever, open ForeverAuras with `/wa`, select **Import** and paste the string.
4. Review the import and choose **Update** if you already have the group. Check for duplicate groups before testing.

Bookmark the latest import link. It stays the same when a new version is published. Updates require a fresh import in game. [Versioned copies](versions/) are available for rollback.

## Alpha testing for Arms and Protection

- **Arms** · With Mortal Strike learned, check stance prompts, Overpower, Rend, Slam and Execute. Overpower should disappear in Defensive Stance for every build.
- **Protection and Fury Prot** · Tank prompts require Vanguard and Defensive Stance. Test against one enemy, two or three enemies, and four or more. Check that Shield Block and Shield Slam disappear without a shield. Shield Slam and Bloodthirst should appear only when learned.
- **Defensive cooldowns** · Look below the rotation for Last Stand below 35% health and Shield Wall below 20% with a shield. Both must be ready to appear together.
- **Known limits** · When aura data is hidden, the rotation estimates durations and stacks from your successful casts. Other players’ debuffs and early Shield Block expiration can make these estimates inaccurate. Switching targets resets target estimates.

## Fury beta and DPS racials in 1.4.1

- Fury now shows only Execute in the main rotation at 20% target health or less, including on packs. The gray reminder stays at half opacity when Execute is unavailable. Heroic Strike and Cleave remain separate.
- Overpower hides after use, on cooldown and during the final 1.5 seconds of the detected proc.
- Hamstring can appear above 85 rage when both Whirlwind and Bloodthirst are on cooldown, even if the game hides their remaining time. Readable timers must exceed 1.5 seconds.
- A separate icon beside Death Wish tracks Eureka!, Elune's Light, Blood Fury or Berserking when learned.

If the game hides target health and you lack rage, the reminder may be missing. Please [report what you see](https://github.com/M36Y/Warrior-HUD/issues/new) with your rage, target health, talent ranks and nearby enemy count.

## Other checks

- **Fury** · Check Whirlwind, Bloodthirst and Execute on single targets and packs. Switch from a low-health target to a healthy one and check that Execute disappears. The main Rend icon has the lowest priority. The separate small reminder has been removed. Watch for Hamstring above 85 rage when both main abilities are on cooldown.
- **Rage** · Check the Berserker Rage prompt with and without Improved Berserker Rage.
- **Target changes** · Enemy counts depend on visible nameplates and available range information. The Arms Rend timer resets when you switch targets. Bleed-immune enemies may still trigger a Rend prompt.

## Feedback

Open an issue with your pack version, ForeverAuras version, talents, stance, target name, enemy count and rage. Include what you expected and what appeared. For Lua errors, attach the full error after removing private information.

## Credits

The swing display uses Vivianus-Power’s Vivi-Pow - Swing and Vivi-Pow - Swing Segments.
