# Deploy the Google Apps Script web app

Configure the Apps Script web app to receive LCStats Relay statistics and write them to Google Sheets.

## Prepare the destination

Create a private spreadsheet with a `Config` tab and a tab for incoming runs.
Set `Config!B1` to the exact name of the run tab. Use these headers in its first
row, in order:

| A | B | C | D | E | F | G | H | I | J | K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quota Number | Day | Moon | Collected | Total | Gift Extra | Lost | Sold | New Quota | Received At | Json |

Keep this spreadsheet private. It contains the full payload from Relay.

## Configure and deploy

`code.gs` accepts game-stat POSTs through an Apps Script web app.
Every request requires the `LCSTATS_TOKEN` script property; the endpoint refuses all writes until it is configured.

1. In the spreadsheet that contains the run tab, open **Extensions > Apps Script**.
   Copy [`code.gs`](../../code.gs) into the project and save.
2. In **Project Settings**, add a Script property named `LCSTATS_TOKEN`.
   Set it to a long, randomly generated value.
3. Deploy the script as a web app from **Deploy > New deployment > Web app**.
   Select the execution identity that has access to the destination spreadsheet.
4. Copy the deployment's `/exec` URL. Keep the URL and token for
   [configuring Relay](set-up-lcstats-overlay.md#4-start-and-configure-lcstats-relay).

Apps Script web-app access and execution identity are separate deployment settings.
If the sender cannot authenticate with Google, the web app may need anonymous
access, but the token remains mandatory and must be kept secret.
Rotate `LCSTATS_TOKEN` immediately if its URL or value is exposed.

Use the `/dev` URL only for development; it is available only to script editors.
Use a versioned `/exec` deployment for normal operation.

See Google's [Web Apps guide](https://developers.google.com/apps-script/guides/web) and
[Properties Service guide](https://developers.google.com/apps-script/guides/properties) for deployment and property details.

> [!NOTE]
> The receiver uses `getActiveSpreadsheet()` to find the destination.
> [Google does not guarantee this behavior for web apps](https://developers.google.com/apps-script/guides/bound#special_methods),
> so it may stop working.

## Continue setup

Next, [start Lethal Company with LCStatsTracker](set-up-lcstats-overlay.md#3-start-lethal-company-with-lcstatstracker).
