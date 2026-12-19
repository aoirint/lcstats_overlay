# Run a session

Follow these steps each time you play with the overlay. If this is your first
session, complete steps 1–4 in [Initial setup](initial-setup.md) first.

![Stats flow from the game PC through Relay and Google Sheets to OBS, with a local copy saved by Relay.](assets/lcstats-overlay-data-flow.svg)

## 1. Start Lethal Company with LCStatsTracker

On the game PC, launch Lethal Company with the LCStatsTracker mod enabled.
Wait for the game to open before starting the Relay connection.

## 2. Start the Relay connection

Open LCStats Relay on the game PC if it isn't already running. Select
**接続開始 (Start connection)**. Leave Relay running.

## 3. Start and finish a day

Open OBS Studio on the stream PC and select the scene with the overlay. If
OBS is set up to use the [local server](initial-setup.md#open-the-overlay-through-a-local-server),
start the server first.

Start a day in Lethal Company and finish it with Relay still connected.
LCStatsTracker sends that day's stats to Relay at the end of the day.

## After the day ends

Relay saves a copy of the day's stats on the game PC. The run spreadsheet
records the day. Google Sheets recalculates the summary and copies the new
values to the display spreadsheet. OBS updates the overlay automatically.
