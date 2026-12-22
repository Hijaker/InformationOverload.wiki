<div align="center">

| This page answers |
|---|
| [Where is my history saved, and what's in it?](#where-is-my-history-saved-and-whats-in-it) |
| [Can I reset my stats and get them back later?](#can-i-reset-my-stats-and-get-them-back-later) |
| [Do late joins and early leaves count toward my records?](#do-late-joins-and-early-leaves-count-toward-my-records) |
| [I picked No when a new patch came out. Can I still split it?](#i-picked-no-when-a-new-patch-came-out-can-i-still-split-it) |
| [Do private games count?](#do-private-games-count) |
| [Does turning off a panel stop I/O recording?](#does-turning-off-a-panel-stop-io-recording) |
| [How do I report a problem?](#how-do-i-report-a-problem) |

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
- Your time in coherency and average distance from teammates, while **Squad Proximity** is on.
- What your own talents and blessings did, as **Talents & Blessings** is set.
- What happened when in the fight, kill streaks, and any records for your class.
- Your saved Psykhanium sessions, and what's needed to compare them.

<details><summary>What a saved loadout can't tell you</summary>

A saved loadout is the gear and choices you had in that mission. It can't prove exactly what every talent was doing at every hit, and the mod doesn't work out how much damage each talent or blessing added. What **Talents & Blessings** recorded of your own build shows on the mission's **Build** tab in Match History.

</details>

## Can I reset my stats and get them back later?

Yes. **Reset Statistics** moves your stats into a backup once you confirm, and keeps your settings. **Restore Latest Backup** or **Restore All Backups** brings that backup back, and keeps any matches you've played since the reset.

They're all on the **Your Data** card under **Settings › Data**, below **Recording**:

- **Restore Latest Backup** or **Restore All Backups** brings back the backup you pick, and keeps matches you've played since. A backup made by an import takes the matches that import added back out, and one made by deleting matches brings them back.
- **Delete Backups** removes those backups for good, and leaves your current stats alone.

- **Rebuild Statistics** recounts records and streaks from your saved Match History. It doesn't change the matches or fill in anything that wasn't recorded.

The **Import** card, at the foot of **Settings › Data**, has the imports:

- **Import I/O Match History** reads I/O match files you've put in `AppData\Roaming\Fatshark\Darktide\InformationOverload\Import`. It keeps every match already on that PC, adds the ones that aren't there yet, and rebuilds your stats. A match already on the PC, in one of its backups, or deleted from its Match History, is skipped, and new matches take numbers after the PC's own and sit among them by date. Two files that share a match number, such as a SoloPlay match and a normal one in a copied data folder, or matches from two PCs, both come in. Private games that an older version of I/O saved without counting them come in counted, and its Mortis Trials come in under **Mortis Trials**. A backup is made first, so **Restore Latest Backup** takes the added matches back out and leaves the history as it was.
- **Import From Other Mods** adds the finished missions that Power DI, Scores and DOPAMINE saved to your Match History. Wins and losses come in. Missions that didn't finish, Expeditions, Mortis Trials and the shooting range don't. A match comes in only if its save has your class, the result, your kills and your damage; one with less is left out and counted. When more than one mod saved the same mission it comes in once, from the mod that saved the most. A DOPAMINE match also gets its squad from a Scoreboard save of the same mission; Scoreboard saves don't come in on their own. A figure a save didn't keep, such as DOPAMINE's useful damage, deaths and pickups, is left out of your averages rather than counted as zero, and a DOPAMINE match shows a dash for **Damage** in Match History. A DOPAMINE match goes under your character of that name and class, where your own matches know it. A Power DI match goes under the patch your own matches of that game version are under. DOPAMINE saves no horde count, so I/O works it out as your total kills less your elites, specials and bosses. It shows as one **Horde** row, with no melee and ranged split, wherever horde kills show. A match from before your first I/O match goes under **Unknown Patch**, so it counts under All Patches only. Your own matches are kept, and the other mods' files are not changed. A backup is made first, so **Restore Latest Backup** takes the imported matches back out. A big import saves in batches as memory fills, and every batch goes into that one backup, so one Restore still takes the whole import out. While it runs, **Abort** stops it and keeps any batches already saved; the button then reads **Resume** and carries on where it stopped. A save too big to load in the memory left is left out, and the result says how many. If the game is already using a lot of memory, it asks you to restart with fewer mods, or **Try Anyway**. Importing again adds only missions that are new, and one you've deleted from Match History stays deleted. While **Saving Is Off** shows, the button says so and nothing is read. Imported matches set no records or bests unless the switch below is on (see [Match History](Match-History#how-do-i-find-a-particular-run)).
- **Imported Matches Count For Records**, at the foot of the **Import** card, is off to start. Switch it on and imported matches hold records and bests like your own, and their estimated clear times, still shown with a **~**, count for fastest clears, Speedrunning, times to beat and averages. Your stats are recounted when you're back in the Mourningstar, and switching it off takes the imports back out of your records.

Read each confirmation before you go ahead, and copy the data folder somewhere safe before you import into a history you care about.

If the file that holds your oldest records, or the one with your Tracked Players, can't be read when the game starts, I/O holds back everything that would save over it.
**Rebuild Statistics**, **Reset Statistics**, the restores, both imports, **Split Patch Records** and deleting a match then say so and change nothing.
Restart the game and they work again once the file reads.
If the next launch can't read it either, I/O takes the file as gone and they work again without it.

## Do late joins and early leaves count toward my records?

That's up to you. **Settings › Counting** decides whether missions you joined late, rejoined or left early count towards records and streaks. Changes are recounted when you're back in the Mourningstar.

These are partial missions: I/O only saw part of the run. A partial mission only covers what you actually played, and doesn't guess at what happened before you joined or while you were disconnected. A loss is different, and can still be a full mission.

Recounting can change your summaries, but not what happened in a saved mission.

The switches are **Late-Join Partial Missions**, **Rejoined Partial Missions** and **Early-Leave Missions**, all on by default. The same tab has **Boss Maps: Time To The Boss Death**, which stops the clear time on boss maps when the final boss dies, **Keep Private Games Separate** (see below), and, last, **Imported Matches Count For Records**, the same switch as in **Settings › Data**.

<details><summary>Fastest clear times have a rule of their own</summary>

For Speedrunning stats and fastest times, only Havoc 40 lets a partial run count. On other difficulties you still see the time, but it won't set a record unless it was a full run. As long as you're there when the map ends, your time is saved. See [Speedrunning](Speedrunning#why-didnt-my-run-set-a-record).

</details>

## I picked No when a new patch came out. Can I still split it?

Yes. **Split Patch Records** shows at the top of the **Your Data** card in **Settings › Data** after you pick No, and **Split** gives the new patch its own records, as if you had picked Yes on the day.
Every match keeps the game version it was played on, so I/O knows which matches belong to the new patch. Matches from before that go by the day the patch came out.
A mission you left or crashed out of keeps the version it was played on, even when I/O saves it after the game has updated.
It also shows while the new patch question is still unanswered, so you can answer there if the popup never came up.
If giving the new patch its own records fails, your matches stay under the current patch and the question comes back at the next launch.
Going back to an older game version, such as leaving a beta branch, asks nothing.

A new patch's records start as a copy of the old patch's, so your bests carry over as the ones to beat. Its counts, such as **Games**, **Wins**, **Total Bosses Killed** and the Team page's tallies, are the new patch's own. Pick **All Patches** to see them added up.

## Do private games count?

Yes, but on their own. With **Keep Private Games Separate** on, as it ships, your private games count in a mode of their own, **Private**, with their own records, bests and streaks, apart from your public games.

Your private games are always in Match History: pick **Private** in its **Mode** choice to see them, every mode together, and fix or delete them there. Your SoloPlay matches are private games too, so they count wherever **Keep Private Games Separate** puts them.

Switch off **Keep Private Games Separate** in **Settings › Counting** and your private games count with your other games in Havoc, Non-Havoc, Expeditions or Mortis Trials, the ones already saved included: their records, bests, streaks and averages go in with the rest, and they show under their own mode in Match History too. A private game you leave part way counts as an early leave, as a public one does. Switch it on again and they go back to **Private**. Changes are recounted when you're back in the Mourningstar.

## Does turning off a panel stop I/O recording?

No. Turning off a screen panel only changes what you see. It doesn't stop missions being recorded. To stop collecting one kind of information, use its own switch:

- Switch off **Burst Limiter Override**, under **Recording** in **Settings › Data**, if you don't want to collect that Ogryn proc information.
- Turn off Psykhanium tracking in **Mod Options** with **Disable All Psykhanium Tracking**.
- Switch off **Squad Proximity**, under **Recording** in **Settings › Data**, if you don't want your time in coherency and average distance from teammates recorded for the **Overview** tab of each mission. It's on to start with.
- **Talents & Blessings**, under **Recording** in **Settings › Data**, decides what each match records of your own talents and blessings, for the mission's **Build** tab. It's **All** to start with, or **Nothing**. **Customise** lets you pick **Talents**, **Melee Blessings** and **Ranged Blessings**, and under **Record When Playing**, which classes it records for. It's experimental.
- **Stats For Tracked Players**, at the top of **Settings › Tracked Players**, decides whether stats are kept for players you track yourself, as well as Steam friends.

## How do I report a problem?

Open **Settings › Help**.

- **Reset Tutorial** plays I/O's first-open intro again the next time I/O opens, and its tip on the next End Screen.
- **Open Wiki** opens this manual in your browser, and **Open Discord** opens I/O's Discord.

- **Make Report** opens a box where you can say what appeared to be the problem, in up to 500 characters, or leave it empty. A report holds your last five matches and game logs. Plus an optional note. Players' names and account IDs are taken out and not sent to the cloud.
- **Open Folder** shows the report in `%APPDATA%\Fatshark\Darktide\InformationOverload\Reports`.
- **Send Report** asks you to confirm, then sends it to the I/O report server. On Windows it sends in the background, so the game carries on as normal. When it's sent, a short code goes to chat. Give that code when you ask about the problem, so your report can be found.

Delete a report from its folder and Help goes back to **No report made yet**, so there's nothing to send. Make a new one.

## Display and controls

**Settings › Display** has:

- **Move And Size**, which opens the Move screen to place and size the scoreboard, the Tracker Panels, **Live Stats**, the **Boss Damage Popup** and the **Mission Timer**: see [Scoreboard and Tracker](Scoreboard-and-Tracker#how-do-i-move-or-resize-the-scoreboard-and-tracker-panel)

- **Favourite Class**, marked in the Overview classes table
- **Name Leave Abusers**, which can hide names in the section on players leaving and show only the counts
- **Pages Keep Your Place**, so when you go to another page and come back, you're where you left off
- **Pages Open On**: **Last Played** opens on the mode of your newest match, **Last Picked** on the mode you last chose

Pages open on the Difficulty and Patch you last picked. On **Last Picked** they open on the Mode you last picked, and before you pick one, on the mode of your last match.

**Mod Options** holds the two keybinds, **I/O's Key** (listed there as **Open Information Overload**, and Tab by default) for the dashboard and **Scoreboard Key**, and the switch for Psykhanium tracking. Most display and screen choices are on the dashboard's own **Settings** page.

## Settings covered on other pages

- **Settings › Screens**, which game screens show Information Overload's panels: [Other Game Screens](Other-Game-Screens#how-do-i-turn-the-game-screen-panels-on-or-off)
- The **Character Select**, **Squad Social** and **Mission Board** tabs: [Other Game Screens](Other-Game-Screens#what-do-the-character-select-and-social-screens-add)
- The **Havoc Board** tab: [Other Game Screens](Other-Game-Screens#what-does-the-havoc-board-add)
- The **End Screen** tab, including **Open Debrief Automatically** and **Prolong End Screen**: [Other Game Screens](Other-Game-Screens#can-i-keep-the-end-screen-up-longer)
- **Settings › Tracked Players**, for managing tracked players, seeing when you last played with each, and picking from recent teammates: [Friends](Friends#how-do-i-add-someone-who-isnt-a-steam-friend)
- Scoreboard keys and layouts, **Move And Size**, and the **Tracker** tab with the **Mission Timer**, **Live Stats** and the **Boss Damage Popup**: [Scoreboard and Tracker](Scoreboard-and-Tracker)
- **Name Leave Abusers** and the **Leave Abuse** label: [Team](Team#what-does-leave-abuse-mean)
- Pinning open the names in the menu down the left: [Getting Started](Getting-Started#how-do-i-find-my-way-around-the-dashboard)

### Nearby questions

- [How do I delete a match?](Match-History#how-do-i-delete-a-match) → Match History
- [How do I add someone who isn't a Steam friend?](Friends#how-do-i-add-someone-who-isnt-a-steam-friend) → Friends
- [Does training count toward my records?](Psykhanium#does-training-count-toward-my-records) → Psykhanium
