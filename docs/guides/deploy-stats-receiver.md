# Deploy the stats receiver

Configure the Apps Script web app to receive LCStats Relay statistics and write them to Google Sheets.

> [!IMPORTANT]
> The current receiver calls `getActiveSpreadsheet()` to find the destination.
> [Google documents that this method is unavailable in a deployed web app](https://developers.google.com/apps-script/guides/bound#special_methods).
> A fresh deployment needs the receiver to open the destination explicitly
> before you can verify data delivery.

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

1. Open the Apps Script project that contains `code.gs`.
2. In **Project Settings**, add a Script property named `LCSTATS_TOKEN`.
   Set it to a long, randomly generated value.
3. Deploy the script as a web app from **Deploy > New deployment > Web app**.
   Select the execution identity that has access to the destination spreadsheet.
4. In LCStats Relay, open GAS Auth and set the deployment's `/exec` URL and the
   same token. Relay sends the token as a `token` query parameter.

Apps Script web-app access and execution identity are separate deployment settings.
If the sender cannot authenticate with Google, the web app may need anonymous
access, but the token remains mandatory and must be kept secret.
Rotate `LCSTATS_TOKEN` immediately if its URL or value is exposed.

Use the `/dev` URL only for development; it is available only to script editors.
Use a versioned `/exec` deployment for normal operation.

See Google's [Web Apps guide](https://developers.google.com/apps-script/guides/web) and
[Properties Service guide](https://developers.google.com/apps-script/guides/properties) for deployment and property details.

## Verify delivery

Send a run through LCStats Relay and check that the configured run tab gains a
row. Once delivery works, [set up the OBS overlay](set-up-obs-overlay.md) with a
separate spreadsheet that contains only stream-safe aggregate values.
