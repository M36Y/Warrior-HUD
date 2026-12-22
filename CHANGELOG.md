# Changelog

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
