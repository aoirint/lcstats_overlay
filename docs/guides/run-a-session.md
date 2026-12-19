# Run a session

Complete [Initial setup](initial-setup.md) before your first session. If the
game and Relay are already running and connected, go straight to
[step 7](#7-start-and-finish-a-day).

## 5. Start Lethal Company with LCStatsTracker

On the game PC, install the
[LCStatsTracker mod](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
if needed and launch Lethal Company with the mod enabled. Wait for the game to
open before starting the Relay connection.

## 6. Start the Relay connection

In LCStats Relay, select **接続開始 (Start connection)**. Leave Relay running.
You do not need to wait for stats here; the mod sends them when the day ends.

## 7. Start and finish a day

Start a day in Lethal Company and finish it with Relay still connected.
LCStatsTracker sends that day's stats to Relay at the end of the day.

## 8. Check the saved stats and update the overlay

### 8-1. Check the local archive

Open the `archive` folder under Relay's local save directory. Check that a new
`.json` file appeared in the date folder.

### 8-2. Check the run sheet

Open the run spreadsheet. Check that the run sheet has a new row and that the
summary formulas include it.

### 8-3. Update and check OBS

Copy the four calculated values into column B of the display spreadsheet's
`Value` tab, next to their matching keys. Check that the OBS preview updates
to match.
