# Warrior HUD by BuJo

**WoW Forever · ForeverAuras · v1.7.0**

> [!WARNING]
> **Arms and Protection (including Fury Prot) are in alpha and have not been tested in game.** Fury remains in beta. Back up your current group before importing.

[Open the latest import](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt) · [Changes](CHANGELOG.md) · [Report a bug](https://github.com/M36Y/Warrior-HUD/issues/new)

Warrior HUD shows PvE rotation prompts for dual-wield Fury, Arms, Protection and Fury Prot. It also tracks rage, melee swings, cooldowns and debuffs.

## Install or update

Upgrading from **BuJo Warrior**? The main group is now **Warrior HUD**. This rename keeps the existing aura UIDs. Choose **Update** for your existing group if offered. Avoid running two copies.

1. Back up your existing group if you have customized it.
2. Open the latest import above. Copy the entire line, including the `!WA:2!` prefix.
3. In WoW Forever, open ForeverAuras with `/wa`, select **Import** and paste the string.
4. Review the import and choose **Update** if you already have the group. Check **Remove Obsolete Auras** to remove old resource arcs, outdated OP icons and experimental keybind labels. Check for duplicate groups before testing.

Bookmark the latest import link. It stays the same when a new version is published. Updates require a fresh import in game. [Versioned copies](versions/) are available for rollback.

## Alpha testing for Arms and Protection

- **Arms** · With Mortal Strike learned, check stance prompts, Overpower, Rend, Slam and Execute. Overpower should disappear in Defensive Stance for every build.
- **Protection and Fury Prot** · Tank prompts require Vanguard and Defensive Stance. Test against one enemy, two or three enemies, and four or more. Check that Shield Block and Shield Slam disappear without a shield. Shield Slam and Bloodthirst should appear only when learned.
- **Defensive cooldowns** · Look below the rotation for Last Stand below 35% health and Shield Wall below 20% with a shield. Both must be ready to appear together.
- **Known limits** · When aura data is hidden, the rotation estimates durations and stacks from your successful casts. Other players’ debuffs and early Shield Block expiration can make these estimates inaccurate. Switching targets resets target estimates.

## Changes in 1.7.0

- Select **Warrior HUD > 01 Fury Rotation > WW > Custom Options**. Toggle Rend (off by default), Overpower, Spearing Strike, Hamstring, stance dancing and Sunder reminders.
- Overpower requires under 40 rage on one target or under 30 on packs. Leave 1.5 seconds for WW and BT and more than 1.5 seconds on the proc. Battle swaps are for Overpower only. Spearing Strike and optional Rend require Battle. No dance during Execute.
- Heroic Strike above 65, Cleave above 60, single-target Hamstring above 85. The swing prompt glows from 90. Sunder refresh defaults to 5 seconds.
- Dynamic swing spending and Death Wish timing are opt-in. Dynamic spending reserves 30 rage when both cooldowns exceed 1.5 seconds outside Execute. Death Wish estimates remaining time from target HP loss after five seconds, suggesting use at 210+ or 30 or fewer seconds left, during Execute or on packs. Target changes and immunity can affect the estimate.
- Hidden rage uses default swing and Hamstring thresholds. Missing cooldown data can suppress stance prompts. Test in game before raiding. Fury is beta and other builds remain alpha.

## Tank rotation

**First priority on every pack size:** If Sunder is active with 7 seconds or less remaining and usable, refresh it before Shield Block, even during SAVE. A missing or expired Sunder follows the normal order below.

| Enemies | Priority after Shield Block |
|---|---|
| 1 | Revenge → BT or Shield Slam → Sunder → Demo → Thunder Clap |
| 2–3 | Revenge → Thunder Clap → BT or Shield Slam → Sunder → Demo |
| 4+ | Thunder Clap → Demo → Revenge → BT or Shield Slam → Sunder |

Fury remains in beta. Arms, Fury Prot and Deep Protection are untested alphas. This build has not been tested in game.

- After urgent Sunder, Shield Block comes first with a shield and no active block buff. Revenge follows on one to three enemies. On four or more, Thunder Clap and Demoralizing Shout move ahead of Revenge.
- SAVE reserves rage for Bloodthirst or a learned Shield Slam with a shield when ready or due within 1.5 seconds. Shield Block, Revenge and multi-target Thunder Clap are exempt. On four or more enemies only a missing Demo can bypass the reserve, never an early refresh.
- Build Sunder to five stacks in normal priority. At full stacks outside the refresh window, it is the last filler only above 70 rage. The small icon shows yellow stacks above white seconds and glows red below five seconds.
- Defensive Heroic Strike and Cleave prompts require more than 50 rage.

Use Demo and Thunder Clap only when missing or at 5 seconds or less on the current target, including on packs. If the game hides rage, the HUD skips the high-rage filler and conservatively reserves rage near the next strike. Hidden cooldowns may use a six-second estimate from a successful cast.

## Fury beta and DPS racials

- At 20% target health or less, Fury shows Execute on a single target. A usable Whirlwind has priority on packs. The gray reminder stays at half opacity when Execute is unavailable. Heroic Strike and Cleave remain separate.
- Overpower hides after use, on cooldown and during the final 1.5 seconds of the detected proc.
- A separate icon beside Death Wish tracks Eureka!, Elune's Light, Blood Fury or Berserking when learned.

If the game hides target health and you lack rage, the reminder may be missing. Please [report what you see](https://github.com/M36Y/Warrior-HUD/issues/new) with your rage, target health, talent ranks and nearby enemy count.

## Other checks

- **Fury** · Check Whirlwind, Bloodthirst and Execute on single targets and packs. Switch from a low-health target to a healthy one and check that Execute disappears. Check optional Rend in Battle and Hamstring above 85 rage.
- **Rage** · Check the Berserker Rage prompt with and without Improved Berserker Rage.
- **Target changes** · Enemy counts depend on visible nameplates and available range information. The Arms Rend timer resets when you switch targets. Bleed-immune enemies may still trigger a Rend prompt.

## Feedback

Open an issue with your pack version, ForeverAuras version, talents, stance, target name, enemy count and rage. Include what you expected and what appeared. For Lua errors, attach the full error after removing private information.
