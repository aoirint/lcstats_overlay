# Set up LCStats Overlay

Install Relay, deploy the Google Apps Script web app, and show your Lethal
Company stats in OBS.

![LCStatsTracker sends stats through Relay and Apps Script to Google Sheets. OBS reads the Value sheet.](assets/lcstats-overlay-data-flow.svg)

1. [Install LCStats Relay](https://github.com/aoirint/lcstats_relay). Install
   [LCStatsTracker](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
   to supply game statistics to Relay.
2. [Deploy the Google Apps Script web app](deploy-google-apps-script-web-app.md).
   Prepare the destination sheet, deploy the web app, and configure Relay with
   the deployment URL and token.
3. [Set up the OBS overlay](set-up-obs-overlay.md). Put stream-safe totals in a
   separate spreadsheet and add the browser source.
4. [Check the display in OBS](set-up-obs-overlay.md#check-the-display). Confirm
   the preview matches the values in the display spreadsheet.
