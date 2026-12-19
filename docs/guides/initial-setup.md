# Initial setup

Set up the overlay and verify it with one day of gameplay.

![Stats flow from the game PC through Relay and Google Sheets to OBS, with a local copy saved by Relay.](assets/lcstats-overlay-data-flow.svg)

## 1. Create the spreadsheets

### Create the run spreadsheet

Create a private spreadsheet with a `Config` tab and a tab for incoming runs.
Choose a name for the run tab and enter it in `Config!B1`. Add these headers to
the run tab's first row, in this order:

| A | B | C | D | E | F | G | H | I | J | K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quota Number | Day | Moon | Collected | Total | Gift Extra | Lost | Sold | New Quota | Received At | Json |

### Add the summary formulas

In the same private spreadsheet, add a tab named `Summary`. In `A1:A4`, enter
`Ship Total`, `Q1 Avg/Med`, `Q2+ Avg/Med`, and `Clear` in that order. Paste the
formulas below into `B1:B4`.

`Q1` means quota 1 and `Q2+` means quota 2 or later. The average and clear-rate
formulas exclude runs on `71 Gordion`.

#### Ship Total (`B1`)

```text
=IFERROR(
  SUM(INDIRECT("'" & Config!B1 & "'!D:D"))
  + SUM(INDIRECT("'" & Config!B1 & "'!F:F"))
  - SUM(INDIRECT("'" & Config!B1 & "'!G:G"))
  - SUM(INDIRECT("'" & Config!B1 & "'!H:H")),
  "-"
)
```

#### Q1 Avg/Med (`B2`)

```text
=IFERROR(
  LET(
    values,
      FILTER(
        INDIRECT("'" & Config!B1 & "'!D:D"),
        INDIRECT("'" & Config!B1 & "'!A:A") = 1,
        INDIRECT("'" & Config!B1 & "'!C:C") <> "71 Gordion",
        ISNUMBER(INDIRECT("'" & Config!B1 & "'!D:D"))
      ),
    FLOOR(AVERAGE(values)) & "/" & FLOOR(MEDIAN(values))
  ),
  "-"
)
```

#### Q2+ Avg/Med (`B3`)

```text
=IFERROR(
  LET(
    values,
      FILTER(
        INDIRECT("'" & Config!B1 & "'!D:D"),
        INDIRECT("'" & Config!B1 & "'!A:A") >= 2,
        INDIRECT("'" & Config!B1 & "'!C:C") <> "71 Gordion",
        ISNUMBER(INDIRECT("'" & Config!B1 & "'!D:D"))
      ),
    FLOOR(AVERAGE(values)) & "/" & FLOOR(MEDIAN(values))
  ),
  "-"
)
```

#### Clear (`B4`)

```text
=IFERROR(
  LET(
    collected,
      FILTER(
        INDIRECT("'" & Config!B1 & "'!D:D"),
        INDIRECT("'" & Config!B1 & "'!C:C") <> "71 Gordion",
        ISNUMBER(INDIRECT("'" & Config!B1 & "'!D:D"))
      ),
    total,
      FILTER(
        INDIRECT("'" & Config!B1 & "'!E:E"),
        INDIRECT("'" & Config!B1 & "'!C:C") <> "71 Gordion",
        ISNUMBER(INDIRECT("'" & Config!B1 & "'!E:E"))
      ),
    TEXT(SUM(collected) / SUM(total), "0.0 %")
  ),
  "-"
)
```

### Create the display spreadsheet

Create a separate spreadsheet with a tab named `Value`. Enter the keys and sample
values in `A1:B4` to test the OBS display before playing:

| Column A | Column B |
| --- | --- |
| Ship Total | 1234 |
| Q1 Avg/Med | 100/100 |
| Q2+ Avg/Med | 200/200 |
| Clear | 58.3 % |

Set sharing on the display spreadsheet to **Anyone with the link > Viewer** so
OBS can read it. Keep the entire run spreadsheet private, including its raw
JSON and player data. Save the display spreadsheet ID for step 4.

## 2. Deploy and configure Google Apps Script

1. In the **run spreadsheet**, open **Extensions > Apps Script**. Copy the
   contents of [`code.gs`](../../code.gs) into the Apps Script project and save.
2. In **Project Settings > Script properties**, add a long, random value for
   `LCSTATS_TOKEN`.
3. Choose **Deploy > New deployment > Web app**. Run it as an account that can
   edit the run spreadsheet. Relay sends the token rather than signing in to
   Google, so the deployment must accept requests without a Google sign-in.
4. Copy the deployed URL ending in `/exec`. Keep it and the token for step 3.
   Keep the token private, and rotate it if its value or a URL containing it leaks.

> [!NOTE]
> The receiver uses `getActiveSpreadsheet()` to find the destination.
> [Google does not guarantee this behavior for web apps](https://developers.google.com/apps-script/guides/bound#special_methods),
> so it may stop working.

## 3. Install LCStatsTracker and configure LCStats Relay

On the game PC, install the
[LCStatsTracker mod](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/).

[Download LCStats Relay](https://github.com/aoirint/lcstats_relay/releases/latest),
extract the archive, and open `lcstats-relay.exe` on Windows. For other
platforms, see [Install and run](https://github.com/aoirint/lcstats_relay#install-and-run).

In **設定 (Settings)**, set the tracker URL and local save directory. Use
`http://127.0.0.1:2145/` for the default tracker address on the same PC.
In **GAS認証 (GAS Auth)**, enter the URL and token from step 2 in their separate
fields. Save the settings, but do not start the connection yet.

## 4. Set up OBS Studio

1. On the stream PC, [download this repository](https://github.com/aoirint/lcstats_overlay/archive/refs/heads/main.zip)
   and extract it.
2. In the extracted folder, copy [`config.example.json`](../../config.example.json)
   to `config.json`. Replace `YOUR_SPREADSHEET_ID_HERE` with the ID of the
   **display** spreadsheet. It's the part of its URL between `/d/` and `/edit`.
3. In OBS Studio, add `index.html` as a **Browser Source** using **Local file**.
   Start with a width of 720 and a height of 120. Check that the sample values
   appear in the preview. The overlay shows `Q2+ Avg/Med`, or `Q1 Avg/Med` when
   `Q2+ Avg/Med` is `-`.

If OBS cannot load `config.json` from a local file, run this command in the
extracted folder with Python installed:

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

Turn off **Local file** in the Browser Source and set its URL to
`http://127.0.0.1:8000/index.html`. Keep the server running while using OBS.

## 5. Verify your first session

Follow [Run a session](run-a-session.md) for one day. Check each stage in
order; the first one that fails narrows down where to look.

### Local archive

A new JSON file appears in the dated folder under Relay's local `archive`
directory. If it doesn't, check that LCStatsTracker was enabled and Relay was
connected to the tracker URL before the day ended. If Relay received the stats,
check which local save directory it uses and whether it can write there.

### Run sheet and summary

The private run sheet has a new row, and the `Summary` formulas include that
run. If the JSON file exists but there's no row, check that Relay uses the
deployed `/exec` URL and the token matches `LCSTATS_TOKEN`. Check Apps Script
**Executions** for a failed request. If the run tab can't be found, check that
`Config!B1` matches its name exactly.

If the row exists but the summary looks wrong, check the formulas in
`Summary!B1:B4` and the run sheet's column order. Not every run changes every
value: average and clear-rate formulas exclude `71 Gordion`.

### OBS preview

The preview shows the values from the display spreadsheet's `Value` tab.
If it still shows the sample values, check that you copied the new summary
values into column B and that `config.json` points to the display spreadsheet
you edited. If the preview is blank or shows an error, check the `Value` tab
name, the keys in column A, and the display spreadsheet's viewer sharing.
For a `CONFIG ERROR`, check that `config.json` is valid JSON next to
`index.html`; use [the local web server in step 4](#4-set-up-obs-studio) if
OBS can't read it as a local file.
