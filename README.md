# LCStats Overlay

A reference Google Sheets integration for
[LCStats Relay](https://github.com/aoirint/lcstats_relay), with an OBS browser
source overlay for the resulting statistics.

## LCStatsTracker

LCStatsTracker is the Lethal Company mod that supplies statistics for this
integration. Get it from [Thunderstore](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
and find its source on [GitHub](https://github.com/MakuAureo/LCStatsTracker).

## Role in the integration

This repository provides the receiver and presentation side of the example:

- `code.gs`: an Apps Script web app that accepts LCStats Relay statistics and
  writes them into Google Sheets.
- Spreadsheet layout and formulas: calculate the values shown on stream.
- `index.html`: an OBS browser source that reads the `Value` sheet.

LCStats Relay receives data from LCStatsTracker, archives it locally and sends
it to the configured receiver. Start with this implementation when setting up
Google Sheets delivery. Alternative receivers must follow
[Relay's delivery contract](https://github.com/aoirint/lcstats_relay/blob/main/docs/architecture/relay-output.md#google-sheets-through-google-apps-script).

## Apps Script Ingestion Security

The receiver requires a configured script token before accepting writes. Follow
[Deploy the stats receiver](docs/guides/deploy-stats-receiver.md) to configure it.

## Documentation

- [Set up the OBS overlay](docs/guides/set-up-obs-overlay.md)
- [Documentation index](docs/README.md)

## Third-Party Software

This overlay bundles `assets/3270-Regular.ttf` from
[rbanffy/3270font](https://github.com/rbanffy/3270font).
The complete attribution and license notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
