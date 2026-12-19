# Set up LCStats Overlay

Set up the sheets, the game PC, and OBS before playing the first day you want
to show on stream. Follow the steps in order.

![LCStats Relay saves game stats locally and sends them to Google Sheets. OBS displays values from the Value sheet.](assets/lcstats-overlay-data-flow.svg)

## 1. Create the Google Sheets

Create the [run spreadsheet and its `Config` tab](deploy-google-apps-script-web-app.md#prepare-the-destination).
Keep this spreadsheet private. Add a summary tab in the same spreadsheet and
set up the [four formulas](set-up-obs-overlay.md#spreadsheet-functions).

Create a separate display spreadsheet with a tab named `Value`. Add the four
[keys and sample values](set-up-obs-overlay.md#spreadsheet-format) so you can
check the OBS display before playing. Share only this display spreadsheet with
[viewer access for OBS](set-up-obs-overlay.md#privacy-and-publication).

## 2. Deploy and configure Google Apps Script

From the run spreadsheet, open **Extensions > Apps Script**. Copy in
[`code.gs`](../../code.gs), set the script token, and
[deploy it as a web app](deploy-google-apps-script-web-app.md#configure-and-deploy).
Keep the deployment URL and token for step 4.

## 3. Start Lethal Company with LCStatsTracker

On the game PC, install the
[LCStatsTracker mod](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
and launch Lethal Company with the mod enabled.

## 4. Start and configure LCStats Relay

On the game PC, [install and start LCStats Relay](https://github.com/aoirint/lcstats_relay#install-and-run).
In **Settings**, set the LCStatsTracker URL and the local save directory. Use
`http://127.0.0.1:2145/` for the default tracker address on the same PC.
In **GAS Auth**, enter the deployment URL and token from step 2 in their separate
fields. Start the Relay connection and leave it running.

## 5. Set up OBS Studio

On the stream PC, [download this repository](https://github.com/aoirint/lcstats_overlay/archive/refs/heads/main.zip)
and extract it. [Configure the OBS overlay](set-up-obs-overlay.md#setup) with the
display spreadsheet ID from step 1. Add `index.html` as a
[Browser Source](set-up-obs-overlay.md#obs-usage) and check that the sample values
appear in the OBS preview.

## 6. Finish a day in Lethal Company

Play until the in-game day ends. LCStatsTracker supplies that day's stats to
Relay at the end of the day.

## 7. Check the saved stats and update the overlay

- Check that Relay created a new `.json` file in the archive under its local
  save directory.
- Check that a new row appeared in the run sheet and that the summary formulas
  include it.
- Copy the four calculated values into column B of the display spreadsheet's
  `Value` tab, in the same rows as their keys. Check that the
  [OBS preview](set-up-obs-overlay.md#check-the-display) updates to match.
