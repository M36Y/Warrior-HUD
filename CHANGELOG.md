# Changelog

[Latest import](Warrior-HUD.txt) · [Version archive](versions/README.md) · [Fury settings](docs/fury.md)

## 1.7.7

- Fury Overpower uses the 1.6.0 proc detection and cooldown checks. **Enable OP rage limits** is off by default. Turn it on under **Warrior HUD - Overpower → Custom Options** for separate single-target and AoE limits (below 40 and 30 by default).
- Fury Spearing Strike follows Overpower in Battle Stance only. Set **Spearing Strike: rage <** in its Custom Options. At 75 rage or higher by default, the rotation skips the spell instead of selecting an invisible icon.
- Both prompts require WW and BT to be on cooldown. When a timer is readable, it must exceed the configured window. Hidden timer values alone no longer block a prompt. Hidden rage bypasses the upper limits.
- Moved NO AUTO ATTACK to X 210, Y 90.

Overpower appeared in game on 1.7.6 with limits off and with the single-target limit set to 40. Version 1.7.7 passed simulation checks. Spearing Strike still needs in-game testing.

## 1.7.3

- The group and every child load only on Warriors in WoW Forever.
- Victory Rush appears beside Battle Shout, above the racial icon, when usable with a valid target and ready. It does not change rotation priority.
- **BuJo - No Auto Attack** shows **NO AUTO ATTACK** in combat when the main-hand swing timer is stopped. Disable it in its own Custom Options. Enabled by default for all Warrior builds.
- Hamstring retains the tested 1.7.2 behavior above 85 rage by default, independent of WW and BT.

Import and simulated trigger checks passed. In-game verification of 1.7.3 is pending.

## 1.7.2 (test)

- Separated the Hamstring indicator from WW and BT.

## 1.7.1

- Configure each Fury spell separately. WW and BT have independent cooldown windows. Execute has a visibility switch. Rend remains off by default.
- Heroic Strike and Cleave now have separate dynamic spending and rage warnings. If Lua cannot read rage, native checks use fixed thresholds above 65 and 60 respectively. Queued attacks remain visible.
- Separated Rend tracking from WW text to preserve target counts and stance hints. Keep Fury Priority enabled.

## 1.7.0

- Select **Warrior HUD > 01 Fury Rotation > WW > Custom Options**. Toggle Rend (off by default), Overpower, Spearing Strike, Hamstring, stance dancing and Sunder reminders.
- Overpower requires under 40 rage on one target or under 30 on packs. Leave 1.5 seconds for WW and BT and more than 1.5 seconds on the proc. Battle swaps are for Overpower only. Spearing Strike and optional Rend require Battle. No dance during Execute.
- Heroic Strike above 65, Cleave above 60, single-target Hamstring above 85. The swing prompt glows from 90. Sunder refresh defaults to 5 seconds.
- Dynamic swing spending and Death Wish timing are opt-in. Dynamic spending reserves 30 rage when both cooldowns exceed 1.5 seconds outside Execute. Death Wish estimates remaining time from target HP loss after five seconds, suggesting use at 210+ or 30 or fewer seconds left, during Execute or on packs. Target changes and immunity can affect the estimate.
- Hidden rage uses default swing and Hamstring thresholds. Missing cooldown data can suppress stance prompts. Test in game before raiding. Fury is beta and other builds remain alpha.

## 1.6.0

- The new resource display tracks main-hand and off-hand swings independently. Equipping a shield or a two-handed weapon hides the off-hand arc.
- The segmented red arc scales to your maximum rage, including 105. The number overlaps the right edge.
- Fury, Arms and tank rotation priorities are unchanged from 1.5.3.
- Choose **Update** and **Remove Obsolete Auras** to clear the old resource display. Disable the separate Swing & Rage TEST group if installed. Warrior HUD already includes the new display.

## 1.5.3

- Fury can suggest Overpower at any rage on one or two targets. Below 5 rage the icon is gray. At 5 or more it glows. With three or more enemies, Overpower appears only in Battle Stance. Whirlwind and Bloodthirst keep priority. Overpower stays hidden during Execute and in Defensive Stance.
- At 20% target health or less, Fury prioritizes Execute on one target. On packs, a usable Whirlwind comes first. Cleave remains separate.
- Watch the enemy count and BATTLE, ZERK, HOLD and SAVE hints. A gray Whirlwind countdown reserves the last 1.5 seconds before it returns when the timer is readable.
- Cleave requires over 50 rage on two enemies or over 45 on three or more when both primary cooldowns exceed 1.5 seconds. Otherwise it requires over 60. Hamstring and Rend are single-target fillers.
- Keybind labels were removed after testing. Choose Update and check Remove Obsolete Auras to clear old labels and duplicate Overpower icons. Back up your customizations first.
- Fury is in beta. Arms, Fury Prot and Deep Protection remain in alpha. This build has not been tested in game.

## 1.4.5

- Arms now recommends usable Slam with Improved Slam from 15 rage. It waits when Mortal Strike is due within 1.5 seconds or Sweeping Strikes is due on packs within 5 seconds, when cooldowns are readable.
- Arms keeps Mortal Strike and Overpower during Execute and skips Rend and Slam. Hamstring requires over 45 rage on one target or over 55 on packs. Heroic Strike requires over 70 and Cleave over 60.
- Dual-wield Fury can suggest Hamstring at 75 rage or more. Rend stays below 75. Tank priorities are unchanged.
- Fury is in beta. Arms, Fury Prot and Deep Protection are in alpha. This version has not been tested in game.

## 1.4.4

- In Fury Prot and Deep Protection, usable Sunder Armor takes first priority with 7 seconds or less left on an active debuff. It bypasses SAVE on any pack size. The small icon still glows red below 5 seconds.
- Fury DPS and Arms are unchanged. Fury remains in beta. Arms and tank builds remain in alpha. This import has not been tested in game.

### Included from 1.4.3 (test build)

- Demo and Thunder Clap now require a missing debuff or 5 seconds or less remaining, even on packs.
- The tank Sunder icon tracks one through five stacks independently of the red glow.

## 1.4.2

Fury remains in beta. Arms, Fury Prot and Deep Protection are untested alphas. This build has not been tested in game.

- Shield Block comes first with a shield and no active block buff. Revenge follows on one to three enemies. On four or more, Thunder Clap and Demoralizing Shout move ahead of Revenge.
- SAVE reserves rage for Bloodthirst or a learned Shield Slam with a shield when ready or due within 1.5 seconds. Shield Block, Revenge and multi-target Thunder Clap are exempt. On four or more enemies only a missing Demo can bypass the reserve, never an early refresh.
- Build Sunder to five stacks or refresh below five seconds. At full stacks outside the refresh window, it is the last filler only above 70 rage. The small icon shows yellow stacks above white seconds and glows red below five seconds.
- Defensive Heroic Strike and Cleave prompts require more than 50 rage. Fury DPS and Arms are unchanged.

## 1.4.1

Fury remains in beta. Arms and Protection (including Fury Prot) are untested alphas. The import has not been tested in game.

- Fury now shows only Execute in the main rotation at 20% target health or less, including on packs. The gray reminder stays at half opacity when Execute is unavailable. Heroic Strike and Cleave remain separate.
- Overpower hides after use, on cooldown and during the final 1.5 seconds of the detected proc.
- Hamstring can appear above 85 rage when both Whirlwind and Bloodthirst are on cooldown, even if the game hides their remaining time. Readable timers must exceed 1.5 seconds.
- A separate icon beside Death Wish tracks Eureka!, Elune's Light, Blood Fury or Berserking when learned.

## 1.4.0

**Arms and Protection (including Fury Prot) are in alpha and have not been tested in game.** Fury remains in beta.

- Added tank priorities for Vanguard in Defensive Stance, with separate priorities for one, two to three, and four or more nearby enemies.
- Added shield and talent checks, a Sunder Armor stack timer, and separate Last Stand and Shield Wall alerts.
- Hid Overpower in Defensive Stance for all builds.
- Tank debuff estimates may be inaccurate when the game hides aura data.

## 1.3.9 · Beta

- Renamed BuJo Warrior to Warrior HUD by BuJo. The main group is now Warrior HUD. The rename preserves aura UIDs, layout and rotation behavior. [Use the new import link](https://raw.githubusercontent.com/M36Y/Warrior-HUD/main/Warrior-HUD.txt).

- Fury now prioritizes Execute on one target. With two or more nearby enemies, usable Whirlwind comes first. Cleave remains a separate next-swing prompt.
- Bloodthirst is hidden during Execute phase. If Execute is unavailable, Overpower and usable Spearing Strike precede the gray 50% Execute reminder.
- Execute glows when the game reports it as usable. When target health is hidden and rage is low, the gray reminder may not appear.
- Arms and Fury priorities above 20% health are unchanged.

## 1.3.8 · Beta

Fury now requires the game to report Execute as usable before displaying the icon. When target health is hidden, the rotation checks current usability instead of retaining an earlier Execute state. Arms is unchanged. In-game verification is pending.

## 1.3.7 · Local test build

Removed the small Fury Rend reminder. The main Fury Rend icon keeps its lowest priority. This change is included in 1.3.8.

## 1.3.6 · Beta

Standardized aura descriptions in English. Rotation priorities are unchanged from 1.3.5. This is the first version archived here.

## 1.3.5

The rage generation prompt for Berserker Rage now requires at least one point in Improved Berserker Rage.

## 1.3.4

Moved Fury Rend to the lowest priority and removed the War Reaver exception. Restored the Arms behavior from 1.3.2.
