<div align="center">

| This page answers |
|---|
| [Which of my weapons hits hardest?](#which-of-my-weapons-hits-hardest) |
| [Where did this weapon land its biggest hits?](#where-did-this-weapon-land-its-biggest-hits) |
| [Which blessings work best on this weapon?](#which-blessings-work-best-on-this-weapon) |
| [Why does my weapon have no per-hit figures?](#why-does-my-weapon-have-no-per-hit-figures) |

</div>

<p align="center"><img src="images/weapons.jpg" alt="Weapons: each weapon with its hits, damage, damage per hit and its damage per hit against every armour type" width="680"></p>

## Which of my weapons hits hardest?

Open **Weapons** and use **Compare** to see weapons alongside one another, choosing melee or ranged and setting the page's scope filters. Then open each weapon's **Per Hit** tab and compare useful damage per hit armour by armour, not just the combined average.

Weapons connects the loadouts recorded in your missions with the weapon information available for those missions. You can browse the weapon cards or compare them side by side. Opening a weapon gives three tabs: **Per Hit**, **By Enemy** and **Blessings**.

**Per Hit** shows:

- useful damage per hit by armour: **Unarmoured**, **Flak**, **Maniac**, **Carapace**, **Unyielding** and **Infested**
- the recorded hit distribution
- overkill information
- the missions contributing to the weapon's figures.

The overall per-hit value depends on what you hit. A weapon used mostly against hordes can have a different average from the same weapon used on elites, and the armour breakdown makes that difference visible. Per-mission points give context around the combined average.

<details><summary>A hit is not a swing or a shot</summary>

Per-hit figures on this page use useful damage: the part of each hit that removed health the enemy still had, not the overkill beyond it.

One attack can hit several enemies, a projectile can produce a direct impact and an explosion, and Burning, Bleeding, Soulblaze and Toxin keep producing damage reports after the attack that caused them. A hit count is therefore not a count of trigger pulls, swings or kills, and it is not a shooting-accuracy percentage. See [Reading Your Statistics](Reading-Your-Statistics#why-dont-hits-match-my-shots-swings-or-kills).

</details>

<details><summary>Set the scope before comparing</summary>

Compare weapons in the same mode, difficulty and patch. A weapon's average across every difficulty answers a different question from its average in Auric missions on the current patch, and balance changes between patches can affect weapons, enemies and builds.

Check the number of contributing missions too. Small samples and exceptional encounters can move an average sharply: a short loss, a boss-heavy mission and a long horde fight need not produce comparable per-hit values, even with the same equipment.

</details>

## Where did this weapon land its biggest hits?

Open the weapon's **By Enemy** tab. It shows the biggest saved hits against enemy types and the weapon's recorded melee cleaves, so you can find which enemies produced its largest results.

Where a source link is available, open the relevant mission to see the conditions behind the hit.

For your biggest hits across every weapon, see [Records](Records#whats-my-best-ever-hit), which can also organise records by weapon when you filter by class. A biggest hit is an exceptional result rather than a typical one; for averages, use **Per Hit**.

## Which blessings work best on this weapon?

Open the weapon's **Blessings** tab. It compares the blessing sets you've used with that weapon by useful damage per hit from the contributing missions, with armour details where available. It is an observation of different loadouts in actual play and does not isolate what any one blessing contributes.

**Example:** compare two blessing sets against **Flak** rather than comparing only their combined averages. Check whether one set has only one mission and the other has twenty before drawing a conclusion.

<details><summary>Why a higher average isn't proof</summary>

If one blessing set averages more damage, differences in attacks, targets, difficulty, other talents and teammates may also explain the result. Damage over time adds to this: not every periodic tick can be traced back to one original shot or one blessing.

Saved loadouts describe the equipment and choices observed for each mission. They do not prove the exact effective state of every talent at every impact, and the mod does not reconstruct how much damage each talent or blessing added.

For a more controlled attack and target comparison, use the [Psykhanium](Psykhanium#how-do-i-test-two-loadouts-against-each-other) bench, which currently focuses on the melee slot and compares per-armour results with your recorded mission averages for the same loadout or weapon. [Ways to Use the Information](Ways-to-Use-the-Information) walks through a full weapon comparison.

</details>

## Why does my weapon have no per-hit figures?

A weapon can appear on the page because it was saved in a loadout, even when it has little usable hit information. The page deliberately leaves the Inferno Force Staff, Purgatus Flamer, Rumbler and Grenadier Gauntlet without per-hit figures, because their hit history is not sufficiently represented there yet.

That does not mean their reported mission damage is zero. Open a mission in [Match History](Match-History#what-can-i-see-inside-one-mission) and use its **Damage** tab to see the mission damage breakdown instead.

A dash or **Not Recorded** means a value is unavailable, not zero.

<details><summary>Damage over time is counted separately</summary>

Damage-over-time totals are kept separately where recorded, and they can make a large contribution even when a weapon's direct-hit history is sparse. A mission's **Damage** tab splits melee, ranged and damage over time, with recorded periodic effects such as **Bleed**, **Burn**, **Soulblaze** and **Toxin** shown on their own.

</details>

## Export Data Sheet

**Export Data Sheet** saves the figures from the view you've selected. It offers three formats and shows a preview and the file name before saving:

- **By Armour (CSV)** and **By Enemy (CSV)**: open one in a spreadsheet to compare the page's recorded figures.
- **Everything (JSON)**: keeps the broader weapon summary.

An export keeps the selected view's coverage and limitations. It does not add missing hits.

### Nearby questions

- [Did switching weapons actually help?](Trends#did-switching-weapons-actually-help) → Trends
- [How do I test two loadouts against each other?](Psykhanium#how-do-i-test-two-loadouts-against-each-other) → Psykhanium
- [What's my best ever hit?](Records#whats-my-best-ever-hit) → Records
