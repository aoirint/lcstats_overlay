# Initial setup

Complete steps 1–4 once. Then follow [Run a session](run-a-session.md)
for steps 5–8. The diagram uses the same step numbers.

![The eight setup steps span the game PC, Google Account, and stream PC. Step 8 checks the archive, run sheet, and OBS.](assets/lcstats-overlay-data-flow.svg)

## 1. Create the Google Sheets

Create the [run spreadsheet and its `Config` tab](deploy-google-apps-script-web-app.md#prepare-the-destination).
In `Config!B1`, enter the name of the tab that receives runs. In a summary tab
in the same spreadsheet, enter the four [keys](set-up-obs-overlay.md#spreadsheet-format)
in column A and the matching [formulas](set-up-obs-overlay.md#spreadsheet-functions)
in column B. Keep the run spreadsheet private.

Create a separate display spreadsheet with a tab named `Value`. Fill columns
A and B with the [keys and sample values](set-up-obs-overlay.md#spreadsheet-format).
Share only that spreadsheet with [viewer access for OBS](set-up-obs-overlay.md#privacy-and-publication)
and keep its ID for step 4.

## 2. Deploy and configure Google Apps Script

In the run spreadsheet, open **Extensions > Apps Script** and copy in
[`code.gs`](../../code.gs). Set `LCSTATS_TOKEN` in **Project Settings >
Script properties**, then [deploy it as a web app](deploy-google-apps-script-web-app.md#configure-and-deploy).
Keep the deployment URL and token for step 3.

## 3. Launch and configure LCStats Relay

On the game PC, [download LCStats Relay](https://github.com/aoirint/lcstats_relay/releases/latest),
extract the archive, and open `lcstats-relay.exe` on Windows. For other
platforms, see [Install and run](https://github.com/aoirint/lcstats_relay#install-and-run).

In **設定 (Settings)**, set the tracker URL and local save directory. Use
`http://127.0.0.1:2145/` for the default tracker address on the same PC.
In **GAS認証 (GAS Auth)**, enter the URL and token from step 2 in their separate
fields. Save the settings, but do not start the connection yet.

## 4. Set up OBS Studio

On the stream PC, [download this repository](https://github.com/aoirint/lcstats_overlay/archive/refs/heads/main.zip)
and extract it. In the extracted folder, [configure `config.json`](set-up-obs-overlay.md#setup)
with the **display** spreadsheet ID from step 1. Add `index.html` as a
[Browser Source](set-up-obs-overlay.md#obs-usage). Before moving on, check that
the OBS preview shows the sample values.

Continue with [Run a session](run-a-session.md#5-start-lethal-company-with-lcstatstracker).
