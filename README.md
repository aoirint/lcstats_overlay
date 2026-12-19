# LCStats Overlay

Display Lethal Company run statistics in OBS. The Apps Script receiver writes
stats from [LCStats Relay](https://github.com/aoirint/lcstats_relay) to Google
Sheets, and the browser source displays the values in the `Value` sheet.

## Set up the overlay

1. [Install LCStats Relay](https://github.com/aoirint/lcstats_relay). Install
   [LCStatsTracker](https://thunderstore.io/c/lethal-company/p/MikuOreo/LCStatsTracker/)
   to supply game statistics to Relay.
2. [Deploy the stats receiver](docs/guides/deploy-stats-receiver.md). Prepare
   the destination sheet, deploy the Apps Script web app, and configure Relay
   with the deployment URL and token.
3. [Set up the OBS overlay](docs/guides/set-up-obs-overlay.md). Put stream-safe
   totals in a separate spreadsheet and add the browser source.
4. [Check the display in OBS](docs/guides/set-up-obs-overlay.md#check-the-display).
   Confirm the preview matches the values in the display spreadsheet.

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
