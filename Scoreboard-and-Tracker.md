<div align="center">

| This page answers |
|---|
| [How do I open the scoreboard?](#how-do-i-open-the-scoreboard) |
| [What does the scoreboard show?](#what-does-the-scoreboard-show) |
| [Can I change the scoreboard's layout or move it?](#can-i-change-the-scoreboards-layout-or-move-it) |
| [Can I see the squad's damage without holding a key?](#can-i-see-the-squads-damage-without-holding-a-key) |
| [Can I see my kill streak and downs during a mission?](#can-i-see-my-kill-streak-and-downs-during-a-mission) |

</div>

<p align="center"><img src="images/squad.jpg" alt="The Squad Table scoreboard: one row per operative with damage, kills, downs and deaths, and a bar splitting each operative's kills by enemy type" width="680"></p>

## How do I open the scoreboard?

During a mission, press **I/O's Key**, which is Tab unless you change it. You choose whether holding or tapping it shows the scoreboard or opens Information Overload. Or bind the separate **Scoreboard Key** to give the scoreboard a key of its own. You can open the scoreboard on the end screen too.

The scoreboard is optional. Both keys are bound in **Mod Options**, where **I/O's Key** is listed as **Open Information Overload**. There are two ways to set them up:

- **I/O's Key alone:** on the **Scoreboard** tab in Settings, set **I/O's Key In Missions** to **Hold For Scoreboard, Tap For I/O**, **Tap For Scoreboard, Hold For I/O**, **Hold For Scoreboard Only** or **Tap For Scoreboard Only**.
- **A key each:** bind the **Scoreboard Key** as well. The scoreboard then has its own key, and **I/O's Key** opens the dashboard.

You can also open the dashboard by typing `/io` or `/io_dashboard` in chat. See [Getting Started](Getting-Started#how-do-i-install-it-and-open-it).

## What does the scoreboard show?

The scoreboard shows your whole squad at a glance, over two pages:

- **Combat:** each operative's damage, kills, elites, specials, downs and deaths. **Extra Stats**, on by default, adds boss damage, weakspots hit, critical hits and kills by kind (**Horde**, **Elites**, **Specials** and **Bosses**) to the **Squad Table** and **Squad Cards**. On the **Squad Table**, a bar along each row splits that operative's kills by enemy kind.
- **Support:** revives, saves, **Time In Coherency**, attacks blocked, attacks dodged, blitzes used and abilities used. The **Squad Table** and **Squad Cards** only have this page with **Extra Stats** on.

**Time In Coherency** is a percentage of the time each operative was alive in the mission. On the **Squad Table** and **Strip**, hover it to see the actual time.

To flip between the pages, hold the scoreboard key and left click. Right click while holding it to bring up a cursor, then hover any figure to see what it counts. You can still walk while you do. On **Squad Cards**, only **Downs** and **Deaths** (when and what) and **Revives** (who) show anything when hovered. On the end screen, click the board to flip it. On a controller, press the button the Tab overlay uses to swap (X, or Square) while you hold the scoreboard to flip it, and **Y** (Triangle) on the end screen.

Like the rest of the dashboard, it keeps your own figures apart from the team's.

The team's total isn't yours, so check whose figure you're reading. [Reading Your Statistics](Reading-Your-Statistics#is-this-number-mine-or-the-teams) explains the labels that tell them apart.

## Can I change the scoreboard's layout or move it?

Yes. Pick from **Squad Table**, **Squad Cards**, **Strip** and **Off**, with a separate choice for missions and for the end screen. The **Move** and **Reset** buttons let you place the panels.

- **Squad Table** is the one in the picture at the top of this page.
- **Off** hides the scoreboard.

Because missions and the end screen each have their own choice, **Scoreboard In Missions** and **Scoreboard On The End Screen**, you can use one layout while you play and another, or **Off**, when the mission ends. Both start on **Squad Cards**.

**Move**, beside each position in Settings, shows a box the size of the panel, so you can see exactly where it'll sit.

**Remove Game's Scoreboard**, on by default, hides the game's own end-of-mission scoreboard and its prompt while I/O's scoreboard is on.

## Can I see the squad's damage without holding a key?

Yes. The **Scoreboard** tab in Settings has two small overlays that show during a mission without any key. Both start off.

- **Live Stats** shows each operative's damage, kills and HP lost, with their class, biggest damage first. Your name is in gold, and so are the most damage, the most kills and the least HP lost.
- **Boss Damage Popup** shows for 12 seconds when a boss dies: how much damage each operative did to it, their share, and the total. Damage no listed operative dealt shows as **Other**, so the rows add up to the total. It only counts damage while the switch is on, and leaves out void shields.

Each has a position with **Move** and **Reset**, **Live Stats Position** and **Boss Popup Position**, and a size, **Live Stats Size** and **Boss Popup Size**, from 40% to 120%. Both start at 65%. **Move** shows the overlay itself, filled with example operatives, so you can see where it'll sit.

Neither shows in the Psykhanium or the Mourningstar, behind a menu, or while the game hides its HUD, such as in a cutscene. They both stop while the **Scoreboard** screen is off in **Settings › Screens**.

## Can I see my kill streak and downs during a mission?

Yes, on the **Tracker Panel**. It shows your mission time, kill streaks, downs and kills. Depending on your settings, it shows beside the Esc menu, with the held scoreboard, while you wait to be rescued, or on the end screen.

<p align="center"><img src="images/tracker.jpg" alt="The Tracker Panel: the map and difficulty, the mission time, kills against the best here split by type, two kill streaks with their bests, and downs and deaths" width="680"></p>

Kills come first, with your best on that map and difficulty beside them and a bar of what kinds of enemy you killed. Once you pass your old best, it reads **Old Best**, in gold. The clock has a bar filling towards your best clear, with the time left to beat it underneath. Ranged Horde shows in steel blue, so you can tell it from Melee Horde's green.

Its settings are on the **Tracker** tab:

- **Tracker Panel On Esc**, on by default, shows it beside the Esc menu. There it matches the menu, 370 tall and 1010 wide.
- **Tracker Panel On Held** adds it to the scoreboard's key.
- **Tracker Panel While Dead** shows it while you wait to be rescued.
- **Tracker Panel On End Screen** shows it above the squad, as wide as the squad, when you hold the key on the end screen. If you have no Match Time best for that map, it uses your mission-clock best clear instead.
- **Tracker Panel Position** and **Tracker Panel Position In The Esc Menu** each have **Move** and **Reset**.
- **Tracker Panel Size** sets its size everywhere but the Esc menu, from 50% to 120%. It starts at the size that fits in the corner above Penances, and **Reset** puts it back.

To see a mission clock in the top left of the screen while you play, turn on **Mission Timer** at the top of **Settings › Tracker**. It hides whenever the game hides its own HUD, such as in a cutscene.

<details><summary>The two kill streaks in the picture</summary>

The panel shows the two kill streaks saved for each mission:

- **Kills Before Taking A Hit** resets when you take any damage, even a hit that only takes Toughness. Blocks and dodges don't reset it.
- **Kills Before Losing Health** resets when you lose health instead.

Neither is the same as the **Kills Without A Down** streak. See [Streaks](Streaks#what-resets-kills-before-taking-a-hit).

</details>

<details><summary>Match Time in your saved records</summary>

Saved clear times use **Match Time** from the game's end-of-match report. That report can arrive after the mission is first saved, so the Match Time shown can change once it comes in. [Speedrunning](Speedrunning#how-is-match-time-measured) explains how Match Time is measured and why it can differ from the in-game clock.

</details>

### Nearby questions

- [How is Match Time measured?](Speedrunning#how-is-match-time-measured) → Speedrunning
- [What resets Kills Before Taking A Hit?](Streaks#what-resets-kills-before-taking-a-hit) → Streaks
- [What does the end screen show me?](Other-Game-Screens#what-does-the-end-screen-show-me) → Other Game Screens
