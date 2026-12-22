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

Check the label. A mission holds your own stats, the whole team's totals and figures for each teammate. Labels such as **Your**, **Whole Team** and **Team Share** tell you whose they are. On a mission's **Damage** tab, the **Operative** you pick says whose damage is shown.

The team's damage isn't your damage.

Classes work the same way. A class breakdown across your teams counts everyone who played that class with you, not just your own characters.

## Why is my useful damage lower than my damage?

Because useful damage leaves out overkill. **Reported damage** is what the game reports for each hit. Of that, **useful damage** is the part that took health the enemy still had, and **overkill** is anything past it.

**Example:** an enemy has 100 health left and your hit reports 350 damage. If the mod saw the enemy's health at the time, that hit counts as:

| Reported damage | Useful damage | Overkill |
|---|---|---|
| 350 | 100 | 250 |

So a big finishing hit can set a damage record while adding much less useful damage than its number suggests.

Your damage for a whole mission is useful damage everywhere: **Overview**, **Match History**, **Classes**, **Trends** and **Most Damage In A Mission**. Single hits, per-hit figures and **Best 10 Seconds** count the whole hit, overkill included. A mission's own **Damage** tab shows both. On **Trends**, **Classes** and **Recent Form**, a match saved before squad damage was kept shows the damage your weapon hits recorded instead. A match imported from DOPAMINE shows its total damage there, overkill included, as DOPAMINE keeps no useful damage. A record-sized hit and a useful-damage average measure different things.

<details><summary>When the split cannot be made (uncertainty)</summary>

The split depends on the enemy's health the mod saw. Several players can hit the same enemy at almost the same moment, so the mod can't always be sure what its health was in between.

When it can't split the damage, it's shown as uncertain, or without an armour split. **Uncertainty** here just means damage the mod couldn't split. It isn't a margin of error covering every possible mistake.

</details>

<details><summary>Shields</summary>

Shields need care. A hit on a shield, including a boss's shield, isn't automatically damage to the enemy's health. Don't treat a blocked hit, a hit with no health reading and a normal damaging hit as the same thing.

</details>

## Why don't hits match my shots, swings or kills?

Because one attack can land several hits. It can hit several enemies, a projectile can hit directly and then explode, and Burning, Bleeding, Soulblaze and Toxin keep doing damage after the attack itself. So a hit count isn't how many times you fired, swung or killed, and it isn't your accuracy.

Damage over time is shown on its own where it was recorded. It can add up to a lot even when a weapon has few direct hits.

<details><summary>Tracing a tick back to its source</summary>

Don't assume every damage-over-time tick can be traced back to one shot or one blessing.

</details>

<details><summary>The order events appear in</summary>

Where events are shown in order, they're in the order the mod saw them. A delayed explosion or burn tick shows when its damage landed, not when the attack started.

</details>

## Why is a number missing or only partly counted?

A dash or **Not Recorded** means there's no figure, not that it's zero. Figures on the same page can come from different numbers of missions, and a **partial mission** only covers the part of the run the mod saw.

**Coverage.** Totals, averages and percentages can each cover different missions. A page might hold 20 missions but only 14 that saved what one figure needs, so check the mission count where it's shown.

**Small samples.** A few missions, or one unusual fight, can swing an average a lot. A short loss, a boss-heavy mission and a long horde fight won't give comparable damage or per-hit figures, even with the same gear.

**Partial missions.** A loss can still be a full mission. A partial mission is one the mod only saw part of, because you joined late, rejoined or left early. It only covers what you actually played, and doesn't guess at what happened before you joined or while you were disconnected.

**After a game patch.** A patch can change something Information Overload records from. Matches it affects read **Partly Recorded** on their own page. They stay in Match History but count in no record, streak or average.

**Settings › Counting** decides whether those partial missions count towards records and streaks. See [Settings and Your Data](Settings-and-Your-Data).

### Nearby questions

- [How do I make sure I'm comparing like with like?](Getting-Started#how-do-i-make-sure-im-comparing-like-with-like) → Getting Started
- [What are my averages, highs and lows?](Match-History#what-are-my-averages-highs-and-lows) → Match History
- [What does "In 8 Of 10" mean?](Dossier#what-does-in-8-of-10-mean) → Dossier
