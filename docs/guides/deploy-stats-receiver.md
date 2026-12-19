# Deploy the stats receiver

Configure the Apps Script web app to receive LCStats Relay statistics and write them to Google Sheets.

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
