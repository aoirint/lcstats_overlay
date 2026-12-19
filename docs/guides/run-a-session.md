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

## 4. Copy the summary values to the display spreadsheet

Copy the four calculated values from the private spreadsheet's `Summary` tab
into column B of the display spreadsheet's `Value` tab, next to their matching
keys.

The overlay refreshes automatically from the `Value` tab. You don't need to
refresh the browser source in OBS.
