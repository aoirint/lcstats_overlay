# Run a session

Use this guide each time you play. If the overlay is not set up yet, start
with [Initial setup](initial-setup.md).

![Stats flow from the game PC through Relay and Google Sheets to OBS, with a local copy saved by Relay.](assets/lcstats-overlay-data-flow.svg)

## 1. Start Lethal Company with LCStatsTracker

On the game PC, launch Lethal Company with the LCStatsTracker mod enabled.
Wait for the game to open before starting the Relay connection.

## 2. Start the Relay connection

Open LCStats Relay on the game PC if it isn't already running. Select
**接続開始 (Start connection)**. Leave Relay running.

## 3. Start and finish a day

Open OBS Studio on the stream PC and select the scene with the overlay.
Start a day in Lethal Company and finish it with Relay still connected.
LCStatsTracker sends that day's stats to Relay at the end of the day.

## After the day ends

Relay saves a local copy of the day's stats and sends them to the run
spreadsheet. Google Sheets recalculates the summary and imports it into the
display spreadsheet's `Value` tab. OBS automatically shows the updated values
once the import arrives.
