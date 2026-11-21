<div align="center">

| This page answers |
|---|
| [Where is my history saved, and what's in it?](#where-is-my-history-saved-and-whats-in-it) |
| [Can I reset my stats and get them back later?](#can-i-reset-my-stats-and-get-them-back-later) |
| [Do late joins and early leaves count toward my records?](#do-late-joins-and-early-leaves-count-toward-my-records) |
| [Does turning off a panel stop I/O recording?](#does-turning-off-a-panel-stop-io-recording) |

</div>

<p align="center"><img src="images/settings-screens.jpg" alt="Settings › Screens: a preview card for each game screen I/O adds to, Character Select, Squad Social, Mission Board, Havoc Board, Scoreboard, Tracker and End Screen, each switched On" width="680"></p>

## Where is my history saved, and what's in it?

On your own PC. Information Overload saves your missions for you, with nothing to press. They usually go in:

`%APPDATA%\Fatshark\Darktide\InformationOverload`

What's saved can include:

- The mission itself: date, map, mode, difficulty, result, patch, modifiers and timing.
- Your character, and who was in your squad, with their names, classes and loadouts.
- Your damage and the team's, kills by type, useful damage and overkill, and your biggest attacks.
- Downs, deaths, disables, pickups, friendly fire, bosses, clutches and players leaving.
- What happened when in the fight, kill streaks, and any records for your class.
- Your saved Psykhanium sessions, and what's needed to compare them.

<details><summary>What a saved loadout can't tell you</summary>

A saved loadout is the gear and choices you had in that mission. It can't prove exactly what every talent was doing at every hit, and the mod doesn't work out how much damage each talent or blessing added.

</details>

## Can I reset my stats and get them back later?

Yes. **Reset Statistics** moves your stats into a backup once you confirm, and keeps your settings. **Restore Latest Backup** or **Restore All Backups** brings that backup back, and keeps any matches you've played since the reset.

They're all in the **Your Data** section under **Settings › Data**:

- **Reset Statistics** moves your stats into a backup once you confirm. Your settings stay.
- **Restore Latest Backup** or **Restore All Backups** brings back the backup you pick, and keeps matches you've played since. A backup made by an import takes the matches that import added back out, and one made by deleting several matches brings them back.
- **Delete Backups** removes those backups for good, and leaves your current stats alone.
- These rows are always there. With no backup they're greyed out and say so.
- **Rebuild Statistics** recounts records and streaks from your saved Match History. It doesn't change the matches or fill in anything that wasn't recorded.
- **Import Match History** reads I/O match files you've put in `AppData\Roaming\Fatshark\Darktide\InformationOverload\Import`. It keeps every match already on that PC, adds the ones that aren't there yet, and rebuilds your stats. A match already on the PC, or in one of its backups, is skipped, and new matches take numbers after the PC's own and sit among them by date. A backup is made first, so **Restore Latest Backup** takes the added matches back out and leaves the history as it was.
- **Import From Power DI** adds the finished missions Power DI saved to your Match History. Wins and losses come in, as long as Power DI still has the mission's own file. Missions that didn't finish, Expeditions, Survival and the shooting range don't. Your own matches are kept, and Power DI's files are not changed. A backup is made first, so **Restore Latest Backup** takes the imported matches back out. A big import saves in batches as memory fills, and every batch goes into that one backup, so one Restore still takes the whole import out. While it runs, **Abort** stops it and keeps any batches already saved; the button then reads **Resume** and carries on where it stopped. A Power DI file too big to load in the memory left is left out, and the result says how many. If the game is already using a lot of memory, it asks you to restart with fewer mods, or **Try Anyway**. While an import runs, the other Your Data actions and deleting matches are greyed out. Importing again adds only Power DI missions that are new, and one you've deleted from Match History stays deleted. Imported matches set no records or bests unless the switch below is on (see [Match History](Match-History#how-do-i-find-a-particular-run)).
- **Imported Matches Count For Records**, right under it, is off to start. Switch it on and matches imported from Power DI hold records and bests like your own, and their estimated clear times, still shown with a **~**, count for fastest clears, Speedrunning, times to beat and averages. Your stats are recounted when you're back in the Mourningstar, and switching it off takes the imports back out of your records.

Read each confirmation before you go ahead, and copy the data folder somewhere safe before you import into a history you care about.

<details><summary>Deleting a match is a different action</summary>

Deleting a match isn't the same as deleting backups. **Delete Match**, on a mission opened from Match History, removes that one mission for good and recounts records and streaks without it. See [Match History](Match-History#how-do-i-delete-a-match).

</details>

## Do late joins and early leaves count toward my records?

That's up to you. **Settings › Counting** decides whether missions you joined late, rejoined or left early count towards records and streaks. Changes are recounted when you're back in the Mourningstar.

These are partial missions: I/O only saw part of the run. A partial mission only covers what you actually played, and doesn't guess at what happened before you joined or while you were disconnected. A loss is different, and can still be a full mission.

Recounting can change your summaries, but not what happened in a saved mission.

The switches are **Late-Join Partial Missions**, **Rejoined Partial Missions** and **Early-Leave Missions**, all on by default. The same tab has **Boss Maps: Time To The Boss Death**, which stops the clear time on boss maps when the final boss dies.

<details><summary>Fastest clear times have a rule of their own</summary>

For Speedrunning stats and fastest times, only Havoc 40 lets a partial run count. On other difficulties you still see the time, but it won't set a record unless it was a full run. As long as you're there when the map ends, your time is saved. See [Speedrunning](Speedrunning#why-didnt-my-run-set-a-record).

</details>

## Does turning off a panel stop I/O recording?

No. Turning off a screen panel only changes what you see. It doesn't stop missions being recorded. To stop collecting one kind of information, use its own switch:

- Switch off **Burst Limiter Override**, under **Recording** in **Settings › Data**, if you don't want to collect that Ogryn proc information.
- Turn off Psykhanium tracking in **Mod Options** with **Disable All Psykhanium Tracking**.
- **Stats For Tracked Players**, in **Settings › Counting**, decides whether stats are kept for players you track yourself, as well as Steam friends.

## Display and controls

**Settings › Display** has:

- **Number Format**: **Compact K/M** or **Full Numbers**
- **Favourite Class**, marked in the Overview classes table
- **Preferred Mode**, the mode every page starts on: **Havoc**, **Non-Havoc** or **Last Game**
- **Pages Keep Your Place**, so when you go to another page and come back, you're where you left off
- **Mission Timer**, the mission clock in the top left while you play
- **Name Leave Abusers**, which can hide names in the section on players leaving and show only the counts

**Mod Options** holds the two keybinds, **I/O's Key** (listed there as **Open Information Overload**, and Tab by default) for the dashboard and **Scoreboard Key**, and the switch for Psykhanium tracking. Most display and screen choices are on the dashboard's own **Settings** page.

## Settings covered on other pages

- **Settings › Screens**, which game screens show Information Overload's panels: [Other Game Screens](Other-Game-Screens#how-do-i-turn-the-game-screen-panels-on-or-off)
- The **Havoc Board** tab: [Other Game Screens](Other-Game-Screens#what-does-the-havoc-board-add)
- The **End Screen** tab, including **Prolong End Screen**: [Other Game Screens](Other-Game-Screens#can-i-keep-the-end-screen-up-longer)
- **Settings › Tracked Players**, for managing tracked players and picking from recent teammates: [Friends](Friends#how-do-i-add-someone-who-isnt-a-steam-friend)
- Scoreboard keys, layouts, **Move** and **Reset**, and the **Tracker** tab: [Scoreboard and Tracker](Scoreboard-and-Tracker)
- **Name Leave Abusers** and the **Leave Abuse** label: [Team](Team#what-does-leave-abuse-mean)
- Pinning open the names in the menu down the left: [Getting Started](Getting-Started#how-do-i-find-my-way-around-the-dashboard)

### Nearby questions

- [How do I delete a match?](Match-History#how-do-i-delete-a-match) → Match History
- [How do I add someone who isn't a Steam friend?](Friends#how-do-i-add-someone-who-isnt-a-steam-friend) → Friends
- [Does training count toward my records?](Psykhanium#does-training-count-toward-my-records) → Psykhanium
