# Initial setup

Set up the overlay once, then play one day to make sure your stats show up in
OBS. You'll need Lethal Company, OBS Studio, and a Google account.

The game PC runs Lethal Company and LCStats Relay. The stream PC runs OBS.
They can be the same computer.

![Stats flow from the game PC through Relay and Google Sheets to OBS, with a local copy saved by Relay.](assets/lcstats-overlay-data-flow.svg)

## 1. Create the spreadsheets

### Create the run spreadsheet

Create a Google spreadsheet for recording your runs. Add two tabs, `Run`
and `Config`. Open `Config` and type `Run` into cell B1. This tells the setup
where to record each day's stats.

Open the `Run` tab and enter these column labels in row 1:

| A | B | C | D | E | F | G | H | I | J | K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quota Number | Day | Moon | Collected | Total | Gift Extra | Lost | Sold | New Quota | Received At | Json |

### Add the summary formulas

In the same spreadsheet, add a tab named `Summary`. Enter the labels in the
cells shown below. For each formula, select its cell in column B and paste
the formula into the formula bar above the sheet.

| Label cell | Label | Formula cell |
| --- | --- | --- |
| A1 | Ship Total | B1 |
| A2 | Q1 Avg/Med | B2 |
| A3 | Q2+ Avg/Med | B3 |
| A4 | Clear | B4 |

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

### Create and link the display spreadsheet

Create a second Google spreadsheet with a tab named `Value`. In that tab,
paste the formula below into cell A1. Replace `RUN_SPREADSHEET_URL` with the
address of the first spreadsheet, leaving the quotation marks in place.

```text
=IMPORTRANGE("RUN_SPREADSHEET_URL", "Summary!A1:B4")
```

If cell A1 shows `#REF!` with an **Allow access** button, select the button to
connect the two spreadsheets. The four labels and their values appear in
columns A and B.

In the **Share** dialog for each spreadsheet, set **General access** as
follows. This sets who can open the URL; it does not send the URL to anyone.

- **Run spreadsheet:** **Restricted**. Knowing the URL does not grant access.
- **Display spreadsheet:** **Anyone with the link > Viewer**, so OBS can read
  it without signing in.

Do not post either spreadsheet URL publicly. Use the display spreadsheet's
URL when setting up OBS in step 4.

## 2. Deploy and configure Google Apps Script

This lets LCStats Relay record each day's stats in your run spreadsheet.

1. In the **run spreadsheet**, open **Extensions > Apps Script**. In the
   editor, replace the sample code with everything in [`code.gs`](../../code.gs)
   and save.
2. Open **Project Settings > Script properties**. Add a property named
   `LCSTATS_TOKEN` and give it a long, random value. This is the secret Relay
   uses to write to your spreadsheet. Save the property.
3. Choose **Deploy > New deployment**, then select **Web app** as the type.
   Set **Execute as** to **Me**, and **Who has access** to **Anyone** so Relay
   can connect without a Google sign-in. Select **Deploy** and approve the
   prompts for your Google account.
4. Copy the web app URL ending in `/exec`. Keep the URL and the token handy
   for step 3. Do not post either publicly.

## 3. Install LCStatsTracker and configure LCStats Relay

On the game PC, install the
[LCStatsTracker mod](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/).

[Download LCStats Relay](https://github.com/aoirint/lcstats_relay/releases/latest),
extract the archive, and open `lcstats-relay.exe` on Windows. For other
platforms, see [Install and run](https://github.com/aoirint/lcstats_relay#install-and-run).

1. In **設定 (Settings)**, set the tracker URL to `http://127.0.0.1:2145/`.
   This is the default address for the mod running on the same PC as Relay.
2. In the same settings, choose a folder for Relay to save a copy of each
   day's stats.
3. In **GAS認証 (GAS Auth)**, paste the web app URL into the URL field and
   the secret token into the token field. Use the values from the Apps Script
   setup in step 2, then save the settings.
   You'll start the connection after launching the game.

## 4. Set up OBS Studio

1. On the stream PC, [download the overlay ZIP](https://github.com/aoirint/lcstats_overlay/archive/refs/heads/main.zip)
   and extract it.
2. In the extracted folder, make a copy of
   [`config.example.json`](../../config.example.json) named `config.json`.
   Open the copy in a text editor. Replace `YOUR_SPREADSHEET_ID_HERE` with
   the part of the **display spreadsheet** URL between `/d/` and `/edit`.
   Leave the quotation marks in place and save the file.
3. In OBS Studio, select the scene where you want the overlay. Under
   **Sources**, select **+ > Browser**. Turn on **Local file** and select
   `index.html` from the extracted folder. Set **Width** to 720 and
   **Height** to 120.

If you see **CONFIG ERROR**, first check that `config.json` is next to
`index.html` and that the spreadsheet ID is still in quotation marks. If
OBS still can't read the file, see [Open the overlay through a local
server](#open-the-overlay-through-a-local-server).

## 5. Verify your first session

Follow [Run a session](run-a-session.md) until you finish your first day in
Lethal Company. Check these results in order. If one is missing, start there.

### Local archive

In the save folder you chose in Relay, open `archive` and then the folder
for today's date. A new `.json` file should appear there.

If it doesn't, check that the LCStatsTracker mod was enabled and that you
started the connection in Relay before finishing the day. If Relay received
the stats, check the save folder in Relay's settings and make sure you can
save files there.

### Run sheet and summary

The `Run` tab should have a new row for that day. If the local file exists
but there's no new row, check the web app URL and token in Relay against
step 2. Then open **Executions** in Apps Script to see whether the write
failed. If Apps Script can't find the `Run` tab, check that cell B1 in the
`Config` tab contains `Run`.

If the row appears but the summary looks wrong, check the four formulas in
the `Summary` tab and the order of the columns in `Run`. Not every day
changes every value: averages and clear rate exclude `71 Gordion`.

### OBS preview

The OBS preview should show the values in the display spreadsheet's
`Value` tab. The overlay shows `Q2+ Avg/Med`, or `Q1 Avg/Med` when
`Q2+ Avg/Med` is `-`.

If `Value` still shows the old results, give Google Sheets time to import
them. If it shows `#REF!`, check the run spreadsheet URL in the formula and
the **Allow access** step. If `Value` is correct but OBS isn't, check the
spreadsheet ID in `config.json`, the `Value` tab name, and whether the
display spreadsheet's **General access** is **Anyone with the link > Viewer**.

## Open the overlay through a local server

Use this only if OBS can't open the overlay as a local file. On the stream PC,
install [Python](https://www.python.org/downloads/) if needed. Open a terminal
in the folder you extracted in step 4 and run:

```sh
python -m http.server --bind 127.0.0.1 8000
```

In the OBS source settings, turn off **Local file** and enter
`http://127.0.0.1:8000/index.html` in **URL**. Keep the terminal open while
using the overlay.
