<div align="center">

| This page answers |
|---|
| [Where is my history saved, and what's in it?](#where-is-my-history-saved-and-whats-in-it) |
| [Can I reset my stats and get them back later?](#can-i-reset-my-stats-and-get-them-back-later) |
| [Do late joins and early leaves count toward my records?](#do-late-joins-and-early-leaves-count-toward-my-records) |
| [Does turning off a panel stop I/O recording?](#does-turning-off-a-panel-stop-io-recording) |

</div>

<p align="center"><img src="images/settings-screens.jpg" alt="Settings › Screens: a preview card for each game screen I/O adds to, Character Select, Squad Social, Mission Board, Scoreboard, Tracker and End Screen, each switched On" width="680"></p>

## Where is my history saved, and what's in it?

On your own PC. Information Overload saves its history locally, and ordinary missions are saved for you with nothing to press. The usual data folder is:

`%APPDATA%\Fatshark\Darktide\InformationOverload`

Saved information can include:

- Mission identity, date, map, mode, difficulty, result, patch, modifiers and timing.
- Your character identity, and the identities, names, classes and loadouts observed for your squad.
- Personal and team damage, kill categories, useful/overkill accounting and attack records.
- Downs, deaths, disables, pickups, friendly-fire incidents, bosses, clutches and departures.
- Recorded combat chronology, kill-survival streaks and any class-specific records that apply.
- Saved Psykhanium sessions and the summaries needed to compare them.

<details><summary>What a saved loadout can't tell you</summary>

A saved loadout describes the equipment and choices observed for that mission. It does not prove the exact effective state of every talent at every impact, and the mod does not provide a complete reconstruction of the damage added by each talent or blessing.

</details>

## Can I reset my stats and get them back later?

Yes. **Reset Statistics** moves your existing statistics into a backup once you confirm, and keeps your settings. **Restore Latest Backup** or **Restore All Backups** brings the chosen backup back while keeping any matches you have played since the reset.

Both are in the **Your Data** section under **Settings › Data**, which provides these distinct actions:

- **Reset Statistics** moves the existing statistics into a backup after confirmation. Settings are kept.
- **Restore Latest Backup** or **Restore All Backups** brings back the chosen backup data while keeping matches played since the reset.
- **Delete Backups** permanently removes those backups while keeping the current statistics.
- **Rebuild Statistics** recounts records and streaks from saved Match History. It does not change the matches or create missing observations.
- **Import Match History** reads match files placed in `InformationOverload\reconstruction_import`. It replaces the active history on that PC and rebuilds statistics. It is not an additive merge into whatever is already there.

Read each confirmation before going ahead, and keep a separate copy of the data folder before replacing or importing an important history.

<details><summary>Deleting a match is a different action</summary>

Deleting a match and deleting backups are different actions. **Delete Match**, on a mission opened from Match History, removes that one mission and recounts records and streaks from the remaining history. It is permanent. See [Match History](Match-History#how-do-i-delete-a-match).

</details>

## Do late joins and early leaves count toward my records?

That is up to you. **Settings › Counting** chooses how late-join, rejoined and early-leave missions contribute to records and streaks. Changes are recounted after you return to the Mourningstar.

These are partial missions: I/O observed only part of the run. A partial result describes the play actually observed; it does not estimate what happened before you joined or while you were disconnected. A loss is a different thing, and can be a full recorded mission.

Recounting can change the summaries without changing what originally happened in a saved mission.

<details><summary>Fastest clear times have a rule of their own</summary>

For Speedrunning stats and fastest times, only Havoc 40 lets a partial run count. On other difficulties you can still see the time, but it will not set a record unless it was a full run. As long as you are present for the end of the map, your time is saved. See [Speedrunning](Speedrunning#why-didnt-my-run-set-a-record).

</details>

## Does turning off a panel stop I/O recording?

No. Turning off an optional screen panel changes what is displayed; it is not a general switch that stops mission recording. To stop collecting a particular kind of information, use its own switch.

- **Burst Limiter Override** recording can be switched off if you do not want to collect that Ogryn proc information.
- Psykhanium tracking can be disabled in **Mod Options**.
- The tracking option in **Settings › Counting** controls whether statistics are kept for players you track manually, alongside Steam friends.

## Display and controls

**Settings › Display** includes:

- compact K/M numbers or full numbers
- a favourite class
- your preferred starting mode
- remembered page positions
- the **Match Time** display
- **Name Leave Abusers**, which can hide names in the departure-pattern section while keeping the counts

**Mod Options** holds the dashboard and scoreboard keybinds, **I/O's Key** and **Scoreboard Key**, and the switch for Psykhanium tracking. Most presentation and screen choices are inside the dashboard's own **Settings** page.

## Settings covered on other pages

- **Settings › Screens**, which game screens show Information Overload's panels: [Other Game Screens](Other-Game-Screens#how-do-i-turn-the-game-screen-panels-on-or-off)
- **Settings › Tracked Players**, for managing tracked players and selecting from recent teammates: [Friends](Friends#how-do-i-add-someone-who-isnt-a-steam-friend)
- Scoreboard keys, layouts, **Move** and **Reset**, and the **Tracker Panel**: [Scoreboard and Tracker](Scoreboard-and-Tracker)
- **Name Leave Abusers** and the **Leave Abuse** label: [Team](Team#what-does-leave-abuse-mean)
- Pinning the navigation rail's names open: [Getting Started](Getting-Started#how-do-i-find-my-way-around-the-dashboard)

### Nearby questions

- [How do I delete a match?](Match-History#how-do-i-delete-a-match) → Match History
- [How do I add someone who isn't a Steam friend?](Friends#how-do-i-add-someone-who-isnt-a-steam-friend) → Friends
- [Does training count toward my records?](Psykhanium#does-training-count-toward-my-records) → Psykhanium
