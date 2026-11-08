<div align="center">

| This page answers |
|---|
| [What's my fastest time on a map?](#whats-my-fastest-time-on-a-map) |
| [How is Match Time measured?](#how-is-match-time-measured) |
| [Why doesn't my time match the in-game clock?](#why-doesnt-my-time-match-the-in-game-clock) |
| [Why didn't my run set a record?](#why-didnt-my-run-set-a-record) |

</div>

<p align="center"><img src="images/speed.jpg" alt="Speedrunning: the fastest clear on every map, with its difficulty and date" width="680"></p>

## What's my fastest time on a map?

**Speedrunning** lists your fastest recorded clears by map, organized by mission area. Open a map to see its fastest time, the date, difficulty and modifiers, and its average time where available, with a link to the mission that set it.

Choose a specific difficulty when comparing clears.

To revisit a fast clear, open **Speedrunning**, select the map and difficulty, then follow the source mission to review the loadout, team and modifiers behind its **Match Time**.

<details><summary>Other places to see clear times</summary>

- The **Runs** list in [Match History](Match-History#how-do-i-find-a-particular-run) shows each mission's **Match Time** and can be sorted to find fast clears.
- The **Clear Times** tab in [Trends](Trends) compares successful runs by map.
- The end screen shows **Match Time** beneath the squad. See [Other Game Screens](Other-Game-Screens).
- During a mission, the **Tracker Panel** can show **Match Time** once the **Match Time** display is enabled in Display settings. See [Scoreboard and Tracker](Scoreboard-and-Tracker).

</details>

## How is Match Time measured?

**Match Time** is the mission duration the game's backend supplies in its end-of-match report, displayed to the millisecond: for example, **32:31.200**. Because it comes from the server, your time on a map is measured exactly the same way as a friend's.

Using the server's own mission timing removes the uncertainty that latency and hardware add. It also means I/O can give you a time for a map you disconnected from, after a crash or similar, as long as you are present for the end of the map.

Saved clear-time comparisons use **Match Time** from the end-of-match report.

<details><summary>Why the time can change after a mission</summary>

The end-of-match report can arrive after the initial save, so the displayed **Match Time** can update once the report is received.

</details>

## Why doesn't my time match the in-game clock?

The clock you see while playing and the backend's report use different timing bases, so the saved **Match Time** can differ from the in-game clock. No fixed offset has been found so far that you could add or subtract to make them agree.

## Why didn't my run set a record?

Only successful clears set clear-time records: defeats stay in [Match History](Match-History) but never qualify. A partial run sets a record only on Havoc 40; on other difficulties you still see its time, but only a full run can set a record.

<details><summary>Partial runs</summary>

A partial run is one I/O observed only part of, such as after a late join or a rejoin. As long as you are present for the end of the map, your time is saved.

- On Havoc 40, partial runs count toward **Speedrunning** stats and Fastest Times.
- On every other difficulty, a partial run's time is shown, but it does not set a record because it was not a full run.

</details>

<details><summary>Havoc's all-difficulty view</summary>

In Havoc's all-difficulty **Speedrunning** view, the page uses the highest Havoc rank available in that scope.

</details>

### Nearby questions

- [How do I find a particular run?](Match-History#how-do-i-find-a-particular-run) → Match History
- [How do I make sure I'm comparing like with like?](Getting-Started#how-do-i-make-sure-im-comparing-like-with-like) → Getting Started
- [Why is a number missing or only partly counted?](Reading-Your-Statistics#why-is-a-number-missing-or-only-partly-counted) → Reading Your Statistics
