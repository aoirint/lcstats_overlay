# Set up the OBS overlay

Configure the spreadsheet and display its aggregate statistics as an OBS browser source.

## Setup

1. Copy `config.example.json` to `config.json`.
2. Replace `YOUR_SPREADSHEET_ID_HERE` with your Google Spreadsheet ID.
3. Make sure the spreadsheet is readable by OBS:
   - Share it with "Anyone with the link can view", or
   - Publish it to the web.

`config.json` is ignored by Git so your spreadsheet ID stays local.

## Privacy and Publication

The spreadsheet ID is an identifier, not a secret or an access-control mechanism.
The overlay must be able to read the `Value` sheet from OBS, so the spreadsheet is shared with
"Anyone with the link" or published to the web.

Google Sheets sharing applies to the entire spreadsheet, not an individual tab.
Only store stream-safe aggregate values in a spreadsheet shared for the overlay.
Keep run history, raw JSON, player information, or any other non-public data in a separate private spreadsheet.

Do not commit `config.json`, a web app URL containing a token, or exported spreadsheet data.
Avoid showing a token in a stream, screenshot, or OBS source configuration.

## Spreadsheet Format

The overlay reads the `Value` sheet as a vertical key-value table.

| Column A | Column B |
| --- | --- |
| Ship Total | 1234 |
| Q1 Avg/Med | 100/100 |
| Q2+ Avg/Med | 200/200 |
| Clear | 58.3 % |

The overlay displays `Q2+ Avg/Med`, but falls back to `Q1 Avg/Med` while `Q2+ Avg/Med` is `-`.

## OBS Usage

Add `index.html` as a Browser Source. Recommended source settings:

- Local file or a locally served URL
- Transparent background
- Width around `720`
- Height around `120`

If your OBS/Chromium environment blocks `fetch("./config.json")` from a local
file, serve this folder with a local static server and use the localhost URL in
OBS.

Example:

```sh
python3 -m http.server 8000
```

Then use:

```text
http://localhost:8000/index.html
```

## Spreadsheet Functions

These formulas expect the run sheet columns to be:

| Column | Value |
| --- | --- |
| A | Quota Number |
| B | Day |
| C | Moon |
| D | Collected |
| E | Total |
| F | Gift Extra |
| G | Lost |
| H | Sold |
| I | New Quota |

Rows whose `Moon` is `71 Gordion` are excluded from the average and clear-rate stats.
`Q1` means `Quota Number` 1, and `Q2+` means all rows whose `Quota Number` is 2 or greater.

### Ship Total

```text
=IFERROR(
  SUM(INDIRECT("'" & Config!B1 & "'!D:D"))
  + SUM(INDIRECT("'" & Config!B1 & "'!F:F"))
  - SUM(INDIRECT("'" & Config!B1 & "'!G:G"))
  - SUM(INDIRECT("'" & Config!B1 & "'!H:H")),
  "-"
)
```

### Q1 Avg/Med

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

### Q2+ Avg/Med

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

### Clear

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
