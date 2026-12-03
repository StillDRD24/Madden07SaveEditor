# Madden07SaveEditor

**Madden 07 Franchise Editor for the original Xbox**

A browser-based editor for **Madden NFL 07 franchise saves on the original Xbox**. Load a save, make your changes, and download a save that is re-checksummed and re-signed, ready to put back on the console.

It's a single HTML file. There's nothing to install, and everything runs locally in your browser: your save and key never leave your computer.

> **Disclaimer:** This is a fan-made tool. It is not affiliated with or endorsed by Electronic Arts. Use it at your own risk and **always keep a backup of your original save.**

---

## Features

### Players

- **Ratings:** edit every attribute, plus age, years pro and name.
- **Body and gear:** height, weight, jersey number, and equipment such as sleeves, gloves, wrist tape, visor and facemask. Grass and turf settings are separate.
- **Auto-OVR:** overall rating updates as you change attributes. **Recalculate stale OVRs** fixes players whose overall is 4+ points off their ratings.
- **Edited players:** see every player you've changed, across all teams.
- **Excel round-trip:** export a team or the whole league to CSV, edit it in Excel, then import it back.
- **Unretire:** bring a player who retired this offseason back as a free agent.
- **Injuries:** see injury type and length, and heal injured players.
- **Clear old contract:** remove leftover contract values that keep a free agent off the free-agent list.

### Contracts

- **Find contracts to adjust:** applies a salary-tier system to the league's top players (85+ OVR) based on position and overall.
- Review the suggested deals, pick the ones you want, and add them to the save. Team salary is updated to match.
- Salary inflation now matches the cap salary inflation of 7.65% each year which will prevent stacked rosters and requires real roster construction.
- See [Contract rules](#contract-rules) below for how deals are calculated.

### Coaches

- Edit coaching staff ratings for any team or the free-agent pool.
- **Add to pool:** put a free-agent coach back into the hiring list during the coaching window.

### Awards

- Change the recorded winner of season awards (MVP, Offensive/Defensive Player of the Year, Offensive/Defensive Rookie of the Year, the top-position awards) and Pro Bowl spots.
- Change the winner of Players of the Week.
- **Suggested winners:** ranks candidates from season stats with weights you can adjust (sacks, INTs, yards, TDs and so on).
  - MVP is adjusted for team record and whether the team made the playoffs.
  - Offensive Player of the Year suggestions are limited to non-QBs.

### Season recap and stats

- **Season recap:** awards, league leaders and final records, downloadable as CSVs for Excel or Power BI.
- **Team stats:** current-season team stats per game or as season totals, sortable and downloadable as CSV.
- **Export all data:** one zip containing every table in the save as CSV.

---

## What you need

1. **An original Xbox that can transfer saves**, usually a modded console with FTP access, such as one running a custom dashboard. You need to copy saves off the console and back onto it.
2. **Madden NFL 07's save signing key.** The Xbox rejects saves that aren't properly signed, so the editor needs this key to sign your edited save. **It isn't included in this project**; you supply it yourself. It's a 32-character hex value. You only paste it once, because your browser remembers it. This can be found online or by utilizing your own XBE with certain tools out there. "**C**an **L**ook up **A**t **U**nder the **D**ining tabl**E**"
3. **A modern browser:** Chrome, Edge or Firefox.

---

## How to use it

1. **Back up your save.** Copy the whole save folder off the Xbox and keep the original somewhere safe.
   - Franchise saves are in `E:\UDATA\4541009F\<save folder>\`.
2. **Open `Madden07SaveEditor.html`** in your browser, either by double-clicking it or dragging it into a browser window.
3. **Paste the signing key** into step 1 on the page.
4. **Choose the save file** in step 2.
   - Pick the file whose name starts with `Fran-` (for example `Fran-NEWY14`).
   - Don't pick `saveimage.xbx` or `SaveMeta.xbx`.
   - The status bar shows the season, salary cap, player count and whether the signature checks out.
5. **Make your edits** in any section. The change counter keeps track, and **Undo all** resets everything.
6. **Click Download signed save.**
   - You get a zip containing the edited save file.
   - The editor checks its own work before saving: if anything doesn't verify, nothing is saved.
7. **Copy the file back** into the **same save folder** on the Xbox, replacing the original, then load it in Madden.

### Tips

- **Don't rename** the `4541009F` folder or the save folders inside it; the game finds saves by those names.
- **Only 5 franchise saves show** in the game's load menu. Move extra save folders somewhere else if one goes missing.
- **Unretire players in the same offseason they retire.** Last year's retirees get recycled into a pool of players.
  - The game may retire an unretired veteran again the following offseason because of his age. Lowering his age helps or you will just need to stay on top of them.
- **Close out each season by downloading the recap CSVs.** Stats and awards only stay in the save while the player is still in the league.

---

## Contract rules

These are the defaults I use for my league. They're a house rule, not how the game itself works, so adjust them to taste in the code. These are built with a mirror towards the current NFL landscape.

**Tier salary (average per year)** = salary cap × 0.9 × position share × tier step

| OVR | Tier | Step | Guaranteed (bonus) share | 5-year bonus split |
|---|---|---|---|---|
| 96–99 | 1 | 1.00 | 60% | 30 / 27 / 23 / 15 / 5 |
| 93–95 | 2 | 0.80 | 55% | 32 / 28 / 22 / 13 / 5 |
| 90–92 | 3 | 0.65 | 45% | 40 / 30 / 20 / 10 / 0 |
| 87–89 | 4 | 0.52 | 30% | 50 / 30 / 20 / 0 / 0 |
| 85–86 | 5 | 0.4225 | 30% | 50 / 30 / 20 / 0 / 0 |

**Position shares:**

| Position | Share
|---|---
| QB | .20
| LE / RE | .1665 
| WR | .14 
| DT | .1265 
| CB | .103 
| LT | .10 
| RT | .095 
| C | .09
| FS / SS | .0845 
| HB | .08
| LG / RG | .08
| MLB | .07
| TE | .065
| OLB | .0545

**How deals are built**

- **Cap hits:** they ramp from 90% of the average in year 1 to 110% in the final year.
- **Bonus:** it's front-loaded, so dead money shrinks as the deal ages. Shorter or longer deals use the same shape, squeezed or stretched to fit.
- **Salary floor:** salary never drops below $1M. Bonus that would push it lower moves to later years.
- **Who gets changed:**
  - New and re-signed deals paying under their tier are raised to it.
  - A player who is now 2+ tiers above what his current deal pays for gets his remaining years rebuilt under his new tier.
  - Nothing is ever lowered, and rookie deals are skipped.
- **Cutting a player:** the game charges the sum of his remaining yearly bonuses against next season's cap.

---

## Known limitations

- **OVR:** the game doesn't always recalculate a player's overall after edits. The editor estimates it with a per-position formula fitted to real game data. It's close, but not exact.
- **Award edits:**
  - Changing an award winner updates both players' career history.
  - The season awards summary screen in the game still shows the original winner.
  - Players of the Week keep their original stat line.
- **Team stats:** they come from the game's season totals. Game-by-game team stats aren't stored in the save; only the latest week's box scores are kept.
- **Unverified:** some coach columns are best guesses (marked with "?" in the editor), and healing injuries hasn't been fully confirmed in game yet.
- **Platform:** only tested with original Xbox franchise saves. PS2, GameCube, PC and Xbox 360 versions use different save formats.

---

## Technical notes (for tinkerers)

- **Database:** saves contain EA's standard "DB" table database, starting at offset `0x29` of the `Fran-` file. It has 177 tables with bit-packed records read least-significant bit first.
- **Checksums:**
  - The database header, the table index, each table header and each table's data have CRC-32 checksums.
  - The CRC is polynomial `0x04C11DB7`, non-reflected, initial value `0xFFFFFFFF`, with no final XOR.
- **Signature:** HMAC-SHA1 over the whole database using the game's signing key, stored right after the database.
- **Main tables:**

  | Table | Holds |
  |---|---|
  | `PLAY` | players |
  | `TEAM` | teams |
  | `COCH` | coaches |
  | `INJY` | injuries |
  | `AYPL` | season awards |
  | `AWPL` | players of the week |
  | `OTRS` | team records |
  | `TSSE` | team season stats |
  | `SCHD` | schedule |

- **Money:** values are in units of $10,000.

---

## License

MIT License: free to use, copy, change and share. The full license text is at the bottom of the HTML file.

If you build on it, a shout-out is appreciated.
