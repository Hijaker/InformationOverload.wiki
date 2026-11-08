<div align="center">

| This page answers |
|---|
| [Is this number mine or the team's?](#is-this-number-mine-or-the-teams) |
| [Why is my useful damage lower than my damage?](#why-is-my-useful-damage-lower-than-my-damage) |
| [Why don't hits match my shots, swings or kills?](#why-dont-hits-match-my-shots-swings-or-kills) |
| [Why is a number missing or only partly counted?](#why-is-a-number-missing-or-only-partly-counted) |

</div>

<p align="center"><img src="images/run-damage.jpg" alt="A mission's Damage tab: damage over the mission, then total, useful damage and overkill" width="680"></p>

## Is this number mine or the team's?

Check the label. A mission can hold your own statistics, the whole team's totals and observations of individual teammates, and labels such as **Your**, **Whole Team**, **One Operative** and **Team Share** tell you whose performance is being shown.

A team's damage total is not your damage total.

The same goes for classes. A class breakdown across your teams includes the operatives of that class who played alongside you; it is not automatically a breakdown of your own characters.

## Why is my useful damage lower than my damage?

Because useful damage leaves out overkill. **Reported damage** is the damage recorded from the game's damage reports, **useful damage** is the part of it accounted for as removing the enemy's remaining health, and **overkill** is the part accounted for beyond that remaining health.

**Example:** an enemy has 100 health left and a hit reports 350 damage. With a current health observation, that hit counts as:

| Reported damage | Useful damage | Overkill |
|---|---|---|
| 350 | 100 | 250 |

So a large finishing hit can be a damage record while contributing less useful damage than its headline number suggests.

Read each page's caption to see which measurement it uses. Weapon per-hit comparisons and Match History's combined damage summaries use useful damage, while other views can show reported damage, explicitly including overkill. A record-sized hit and a useful-damage average are different measurements.

<details><summary>When the split cannot be made (uncertainty)</summary>

The useful/overkill split depends on observed health. Several players can hit the same enemy almost together, so the mod cannot independently prove every intermediate health value.

Where the split is unavailable, the information can be shown as uncertain, or without an armour split. **Uncertainty** here describes damage the mod could not split; it is not a confidence interval covering every possible measurement error.

</details>

<details><summary>Shields</summary>

Shield absorption and boss shields need care: a shield interaction is not automatically enemy health damage. An absorbed hit, missing health information and an ordinary damaging hit should not be treated as interchangeable observations.

</details>

## Why don't hits match my shots, swings or kills?

Because one attack can produce several hits. It can hit several enemies, a projectile can produce a direct impact and an explosion, and Burning, Bleeding, Soulblaze and Toxin can keep producing damage reports after the original attack. A hit count is therefore not a count of trigger pulls, swings or kills, and it is not a shooting-accuracy percentage.

Damage-over-time totals are shown separately where they were recorded. They can make a large contribution even when a weapon's direct-hit history is sparse.

<details><summary>Tracing a tick back to its source</summary>

Do not assume that every periodic tick can be uniquely traced back to one original shot or one blessing.

</details>

<details><summary>The order events appear in</summary>

Where chronology is available, it reflects when events were observed. A delayed explosion or burning tick appears when its damage is reported, rather than being moved back to when the attack began.

</details>

## Why is a number missing or only partly counted?

A dash or **Not Recorded** means a value is unavailable, not that it is zero. Figures on the same page can come from different numbers of missions, and a **partial mission** covers only the part of the run the mod saw.

**Coverage.** Totals, averages and percentages can have different coverage. A page may contain 20 missions but only 14 with the information needed for a particular measurement, so read the contributing count where it is shown.

**Small samples.** Small samples and exceptional encounters can move an average sharply. A short loss, a boss-heavy mission and a long horde fight need not produce comparable damage or per-hit values, even with the same equipment.

**Partial missions.** A loss can still be a full recorded mission. A partial mission instead means the mod observed only part of the run, such as after a late join, a rejoin or an early departure. It describes the play actually observed; it does not estimate what happened before you joined or while you were disconnected.

**Settings › Counting** controls whether those partial categories contribute to records and streaks. See [Settings and Your Data](Settings-and-Your-Data).

<details><summary>Reconnects</summary>

Reconnect handling can bring the recorded portions of a mission together. Missing intervals remain missing, and an uninterrupted combat streak should not be assumed to continue through an observation gap.

</details>

### Nearby questions

- [How do I make sure I'm comparing like with like?](Getting-Started#how-do-i-make-sure-im-comparing-like-with-like) → Getting Started
- [What are my averages, highs and lows?](Match-History#what-are-my-averages-highs-and-lows) → Match History
- [What does "In 8 Of 10" mean?](Dossier#what-does-in-8-of-10-mean) → Dossier
