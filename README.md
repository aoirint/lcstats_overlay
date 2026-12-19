# LCStats Overlay

Display Lethal Company run statistics in OBS. The Apps Script receiver writes
stats from [LCStats Relay](https://github.com/aoirint/lcstats_relay) to Google
Sheets, and the browser source displays the values in the `Value` sheet.

## Set up the overlay

Install [LCStatsTracker](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
and [LCStats Relay](https://github.com/aoirint/lcstats_relay) before configuring the
receiver.

1. [Deploy the stats receiver](docs/guides/deploy-stats-receiver.md). Prepare
   the destination sheet, deploy the Apps Script web app, and configure Relay
   with the deployment URL and token. Check that a relayed run adds a row.
2. [Set up the OBS overlay](docs/guides/set-up-obs-overlay.md). Put stream-safe
   totals in a separate spreadsheet, add the browser source, and check that OBS
   shows those values.

## Apps Script Ingestion Security

The receiver will not accept writes until you configure its script token.
Keep the token and raw run data private. See
[Deploy the stats receiver](docs/guides/deploy-stats-receiver.md).

## Documentation

See the [documentation index](docs/README.md) for delivery contracts and
maintenance procedures.

## Third-Party Software

This overlay bundles `assets/3270-Regular.ttf` from
[rbanffy/3270font](https://github.com/rbanffy/3270font).
The complete attribution and license notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
