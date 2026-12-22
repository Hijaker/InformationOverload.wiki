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

Open **Weapons** and click **Compare** to see your weapons side by side. Pick a **Slot** and **Class**, and set the page's filters. Then open each weapon's **Per Hit** tab and compare damage per hit armour by armour, not just the overall average.

Weapons shows how hard each weapon you've used hits, from the missions you took it on. **Slot** picks melee, ranged, or a kind of damage over time such as **Burn**. A Psyker's **Brain Burst** and **Smite** get cards of their own too, under **All Slots**.

A weapon with a special attack has a **Hits** choice to show **All Hits**, **Without Special** or **Special Only** (for a ranged weapon, **Regular Attack** or **Special Only**). **By Enemy** covers every hit, so it's hidden while **Without Special** or **Special Only** is picked. For Soulblaze, a **Staff** choice splits loadouts with and without the Inferno Force Staff.

The overall per-hit figure depends on what you hit. A weapon you mostly use on hordes can average differently from the same weapon used on elites, and the armour breakdown shows that difference. The points for each mission put the overall average in context.

<details><summary>A hit is not a swing or a shot</summary>

Per-hit figures on this page are total damage per hit, overkill included, with the overkill share beside them. Overkill is the part of a hit past the health the enemy still had.

See [Reading Your Statistics](Reading-Your-Statistics#why-dont-hits-match-my-shots-swings-or-kills).

</details>

<details><summary>Set the scope before comparing</summary>

Compare weapons in the same mode, difficulty and patch. A weapon's average across every difficulty tells you something different from its average in Auric missions on the current patch, and balance changes between patches can change weapons, enemies and builds.

</details>

## Where did this weapon land its biggest hits?

Open the weapon's **By Enemy** tab. It shows the weapon's biggest hit on each enemy type, with explosions marked, and its **Biggest Cleaves**, so you can see which enemies it hit hardest.

Where there's a link, click it to open the mission and see what was going on when you landed the hit.

For your biggest hits with any weapon, see [Records](Records#whats-my-best-ever-hit), which can also sort records by weapon once you filter by class. A biggest hit is a one-off, not your usual. For averages, use **Per Hit**.

## Which blessings work best on this weapon?

Open the weapon's **Blessings** tab. It puts the two blessing sets you've used most on that weapon side by side, by total damage per hit, armour by armour, from the missions behind them. The blessings that differ between the two are highlighted. If you've only used one set so far, it lists your weapons that have two sets with the current filters. It compares different loadouts in real games, so it can't pick out what any one blessing adds.

**Example:** compare two blessing sets against **Flak** rather than just their overall averages. Check whether one set has only one mission behind it and the other has twenty before you decide.

<details><summary>Why a higher average isn't proof</summary>

If one blessing set averages more damage, it might be down to different attacks, targets, difficulty, other talents or teammates. Damage over time muddies it further: not every tick can be traced back to one shot or one blessing.

For what your own blessings did in one match, open it in [Match History](Match-History#what-can-i-see-inside-one-mission) and use its **Build** tab, recorded under **Talents & Blessings** in **Settings › Data**.

For a fairer test of attacks and targets, use the [Psykhanium](Psykhanium#how-do-i-test-two-loadouts-against-each-other) bench. [Ways to Use the Information](Ways-to-Use-the-Information) walks through a full weapon comparison.

</details>

## Why does my weapon have no per-hit figures?

A weapon can show up here just because it was in a saved loadout, even with few hits recorded. A weapon whose missions recorded no hits at all shows **No Hit Numbers For This Weapon**.

Older matches can be missing figures too. A match saved before hits were split by attack counts under **All Hits**, and under **Regular Attack** for a ranged weapon. It is left out of **Without Special** and **Special Only**, and its Force Staff hits were never counted. A ranged weapon's **Regular Attack** also counts the hits no attack could be named for. A Flamer's or Flamer Pistol's **Regular Attack** figures include its burn: its own burn where the match kept it apart, otherwise every burn in the match.

That doesn't mean the weapon did no damage in those missions. Open a mission in [Match History](Match-History#what-can-i-see-inside-one-mission) and use its **Damage** tab to see the mission's damage instead.

<details><summary>Damage over time is counted separately</summary>

A mission's **Damage** tab splits melee, ranged and damage over time, with **Bleed**, **Burn**, **Soulblaze**, **Toxin** and **Sanctification** shown on their own.

</details>

## Export Data Sheet

**Export Data Sheet** saves the figures from the view you've picked. It has three formats, and shows a preview and the file name before saving:

- **By Armour (CSV)** and **By Enemy (CSV)**: open one in a spreadsheet to compare the page's figures.
- **Everything (JSON)**: the fuller weapon summary.

An export has the same gaps as the view it came from. It doesn't fill in missing hits.

The file is named after the weapon.
A weapon whose name isn't written in plain Latin letters is named by the game's own id for it, such as `chainsword_p1_m1`, so two such weapons don't share a file.

### Nearby questions

- [Did switching weapons actually help?](Trends#did-switching-weapons-actually-help) → Trends
- [How do I test two loadouts against each other?](Psykhanium#how-do-i-test-two-loadouts-against-each-other) → Psykhanium
- [What's my best ever hit?](Records#whats-my-best-ever-hit) → Records
