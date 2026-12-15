<div align="center">

| This page answers |
|---|
| [How do I find a particular run?](#how-do-i-find-a-particular-run) |
| [What are my averages, highs and lows?](#what-are-my-averages-highs-and-lows) |
| [What can I see inside one mission?](#what-can-i-see-inside-one-mission) |
| [How do I delete a match?](#how-do-i-delete-a-match) |

</div>

<p align="center"><img src="images/history.jpg" alt="Match History's Matches list: date, mission, difficulty, result, class, kills, damage and clear time for each run" width="680"></p>

## How do I find a particular run?

Match History is every mission you've played, one row each. The **Matches** tab is the list, and the **Summary** tab sums it up.

Each row shows:

- the date and match number, counted in date order
- the map, difficulty and whether you won. A Havoc map also says which enemies it had: **Scabs**, **Dregs** or **Mixed**
- your class
- your kills and useful damage
- **Time**, how long the clear took. A loss, or a win with no time saved, shows a dash (see [How is Match Time measured?](Speedrunning#how-is-match-time-measured))

A mission you only saw part of, such as one you joined late, rejoined or left early, is drawn as a quieter, dimmer row, and resting the pointer on its **Victory** or **Defeat** says **Partial** (see [Why is a number missing or only partly counted?](Reading-Your-Statistics#why-is-a-number-missing-or-only-partly-counted)).

A mission brought in with **Import From Other Mods** shows a small download symbol at the start of its row, before the date, and resting the pointer on the symbol says which mod it came from, such as **Imported From Scores**. A second line says **Class From DOPAMINE** or **Squad From Scoreboard** when those parts came from another mod's copy of the same mission. Its page says so beside the result. It still counts in your games, wins, totals, averages and streaks, but it sets no records or bests unless you switch on **Imported Matches Count For Records** in **Settings › Data**. The other mods keep no exact clear time, so an imported win's **Time** is an estimate from the mission's length as that mod saved it, shown with a **~** in front, and resting the pointer on it says **Estimated**. Until that switch is on, the estimate counts for no fastest clear, record or average. See [Settings and Your Data](Settings-and-Your-Data#can-i-reset-my-stats-and-get-them-back-later).

The list loads more matches as you scroll down.

**Sort** the list to bring up your newest runs, oldest runs, biggest damage, most kills or fastest clears. Clicking the **Date**, **Kills**, **Damage** or **Time** heading sorts by it too, and clicking **Date** again flips between newest and oldest.

**Filter** it by **Result**, **Date**, **Your Class**, **Team Had**, **Played With (All Of)** and **Maps**. Havoc adds **Modifiers (All Of)** and **Enemy Type**. The **Mode**, **Difficulty** and **Patch** choices at the top of the page narrow it first. **Mode** picks **Havoc**, **Non-Havoc**, **Expeditions**, **Mortis Trials** or **Private**.

**Private** in **Mode** lists your private games of every mode together. Its **Difficulty** lists every mode's difficulties, an Expedition's or Mortis Trial's named as one, such as Expedition Damnation or Mortis Trial Damnation, and Havoc's filters apply to its Havoc games. You can open, fix and delete a private game there as from any list. Your SoloPlay matches are private games too, so they're listed there and count like any other private game. Older SoloPlay matches move over from SoloPlay's own history on their own, once, with a backup made first. A SoloPlay Havoc match an older version saved as a public one, with nobody in it but you, becomes a SoloPlay match on its own too.

With **Keep Private Games Separate** switched off, a private game counts under its real mode (Havoc, Non-Havoc or Expeditions) and shows there too, as any counted match does. **Private** is then only in Match History's **Mode**, and other pages keep the mode you had before you picked it. See [Do private games count?](Settings-and-Your-Data#do-private-games-count)

- **Team Had** picks the classes your teammates played.
- **Played With (All Of)** picks the players you were with.
- **Modifiers (All Of)** picks Havoc modifiers.
- **Date** picks **Last 7 Days**, **Last 30 Days** or **This Patch**.

In **Maps**, rest the pointer on a map and click **Only** to pick just that one. **All Maps** picks them all again. **Clear All** takes every filter off, and **Done** closes the panel.

**Example:** filter to Zealot, one map and wins to see just your Zealot clears of that map. Then add a teammate to see how you do together.

## What are my averages, highs and lows?

Open the **Summary** tab. It sums up every mission your filters let through, and the **Statistic** choice switches it between **Average**, **Max** and **Min**. On **Private** it sums up only the private games that count, never an older SoloPlay match that hasn't moved over yet, and says **No Counted Matches** when none do.

It covers:

- games played and won
- useful damage, yours and the team's
- each class's share
- damage by armour
- kills by enemy type (**Trash Enemies**, **Elites**, **Specials** and **Bosses**), split into melee and ranged where enemies have fixed roles
- downs, deaths and pickups, for the team, for you and for each class
- friendly fire

Damage here is useful damage, the part of each hit that actually took health off the enemy, not counting overkill (see [Why is my useful damage lower than my damage?](Reading-Your-Statistics#why-is-my-useful-damage-lower-than-my-damage)).

**Your Class** narrows every card to the missions you played on that class. The class breakdown under **Team Damage** is different: it covers everyone in your teams who played each class, not just you.

Click the link beside a high or low to open the mission it came from.

**Example:** your average useful damage is what a normal game looks like for you. Your max is your best game, so open it to check it wasn't a one-off.

<details><summary>Why the highs don't all come from one game</summary>

Each high and low is picked on its own. Your most team damage, a class's biggest share and your most pickups can all come from different missions. The link beside each one shows which.

</details>

<details><summary>Which missions count towards highs and lows</summary>

Highs and lows come from missions that finished, wins and losses both, not from ones you left early. They also depend on your filters and on which missions saved that figure.

They're worked out in the Mourningstar the first time. Until then the tab shows **Preparing Saved Matches**.

</details>

## What can I see inside one mission?

Click a run to open it. It has up to seven tabs, **Debrief**, **Build**, **Overview**, **Damage**, **Friendly Fire**, **Deaths** and **Attacks**. A tab only shows when the mission saved what it needs. A run opens on **Debrief**, or on **Overview** when it has no End Screen to show, and **Back** returns to the tab you left it on. The top of the page shows the mission's mode, difficulty and patch.

- **Debrief:** each mission's End Screen, just as it looked when the mission ended. Click a teammate's card to see theirs. Missions from before Minute By Minute was added show downs and deaths on two lanes instead.
- **Build:** the weapons, blessings, curios and talent tree of whichever operative you pick with **Operative**. A Hive Scum's tree switches between **Talents** and **Stimm Lab**. Resting the pointer on a blessing shows its text, and what it did **In This Match** where that was recorded. **What Your Talents Did** shows what your talents and blessings did in that match, as **Talents & Blessings** under **Recording** in **Settings › Data** records them. Its **Spreadsheet** view lists each one with its **Kind**, **Measure** and **Result**: click a heading to sort by it, or a row to open its card. **Coverage** sets each talent's **Share Of Attacks** beside its **Average Bonus**. Only your own talents and blessings are recorded, so a teammate's card, or a match that recorded none, says **Not recorded for this match.** and lists the picks instead. It's experimental. **Copy Build** on the talent tree saves their talents as a new loadout preset on the character you're playing, if it's the same class, with as many talents as that character has the points for.
- **Overview:** a graph of the team's damage across the mission, then the result, **Clear Time**, any modifiers, the squad, everyone's damage and share, damage by armour, pickups, downs and kill streaks. A Mortis Trial also shows the waves survived, the island and your boon family, and a **Boons** card with the boon you got at each wave. A teammate who isn't a Steam friend has a **Track** button (see [Friends](Friends#how-do-i-add-someone-who-isnt-a-steam-friend)). **Squad Proximity** shows your **Time In Coherency** and **Average Distance** for each teammate, with a first row for time in coherency with any of them. Coherency is a share of the mission's time, and distance uses the time you were seen together. Bots are left out, and a Cyber-Mastiff counts when its owner's talent makes it count for coherency. It's recorded and shown while **Squad Proximity** is on, under **Recording** in **Settings › Data**, as it ships.
- **Damage:** damage for the whole team or one operative, picked with **Operative**, split into melee, ranged, companion and damage over time, with Bleed, Burn, Soulblaze and Toxin shown on their own. Pick one with **Damage Type**. It also shows overkill, damage an enemy's hit cap held back as **Prevented By Hit Cap**, and any damage the mod couldn't split.
- **Friendly Fire:** who hurt who, and how much.
- **Deaths:** every down, death and pickup, with what caused it and who helped where it's known.
- **Attacks:** an operative's kills by type (**Melee Horde**, **Ranged Horde**, **Elites**, **Specials** and **Bosses**; your own row on a DOPAMINE import has one **Horde** row instead, worked out as your total less the rest) and their biggest attacks: **Biggest Single-Target Hit**, **Biggest Melee Cleave** and **Biggest Single Explosion (One Target)**, with the weapon, enemy and armour where saved.

[Last Mission](Last-Mission) opens your newest run the same way.

<details><summary>Explosions and the biggest single-target hit</summary>

An explosion only counts as your biggest explosion, never also as your **Biggest Single-Target Hit**. Some older missions saved their biggest explosion as both. Those now show no single-target hit rather than the explosion twice.

</details>

<details><summary>Setting a time on a Havoc 40 win</summary>

A Havoc 40 win you didn't play from the start has no time of its own. Its page has a **Set Mission Time** button, then **Change Mission Time**, so you can type it in yourself. See [Speedrunning](Speedrunning#why-didnt-my-run-set-a-record).

</details>

<details><summary>Useful damage, overkill and uncertainty</summary>

Useful damage is the part of a hit that took the enemy's last health. Overkill is anything past that. Uncertainty is damage the mod couldn't split between the two. There's a worked example under [Why is my useful damage lower than my damage?](Reading-Your-Statistics#why-is-my-useful-damage-lower-than-my-damage)

</details>

## How do I delete a match?

Open the mission and click **Delete Match**. It removes that mission and recounts your records and streaks without it. A backup is made first, so **Restore Latest Backup** under **Settings › Data** brings it back.

To delete several at once, click **Select** at the right of the **Matches** tab. Tick the matches you want gone, or tick the box in the heading to pick every match your filters show, then click **Delete** with the count on it. Hold the click and drag down the list to tick every row you pass over. A backup is made first, so **Restore Latest Backup** under **Settings › Data** brings them back. **Cancel** or **Back** leaves without deleting anything.

An older SoloPlay match that hasn't moved over yet has no backup, so deleting one can't be undone.

<details><summary>Deleting a match isn't a reset</summary>

Deleting matches only removes those missions. Resetting your stats and deleting backups are separate, under **Settings › Data**. Read [Settings and Your Data](Settings-and-Your-Data) before using either.

</details>

### Nearby questions

- [How do I add someone who isn't a Steam friend?](Friends#how-do-i-add-someone-who-isnt-a-steam-friend) → Friends
- [What resets Kills Before Taking A Hit?](Streaks#what-resets-kills-before-taking-a-hit) → Streaks
- [Am I getting better over time?](Trends#am-i-getting-better-over-time) → Trends
