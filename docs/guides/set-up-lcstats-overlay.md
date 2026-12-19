# Set up LCStats Overlay

Install Relay, deploy the Google Apps Script receiver, and show your Lethal
Company stats in OBS.

1. [Install LCStats Relay](https://github.com/aoirint/lcstats_relay). Install
   [LCStatsTracker](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
   to supply game statistics to Relay.
2. [Deploy the stats receiver](deploy-stats-receiver.md). Prepare the destination
   sheet, deploy the Apps Script web app, and configure Relay with the deployment
   URL and token.
3. [Set up the OBS overlay](set-up-obs-overlay.md). Put stream-safe totals in a
   separate spreadsheet and add the browser source.
4. [Check the display in OBS](set-up-obs-overlay.md#check-the-display). Confirm
   the preview matches the values in the display spreadsheet.
