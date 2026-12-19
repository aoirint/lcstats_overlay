# LCStats Overlay

Display Lethal Company run statistics in OBS. The Apps Script receiver writes
stats from [LCStats Relay](https://github.com/aoirint/lcstats_relay) to Google
Sheets, and the browser source displays the values in the `Value` sheet.

## For overlay users

Follow [Initial setup](docs/guides/initial-setup.md) once, then
[run a session](docs/guides/run-a-session.md) to show your stats in OBS.

## Apps Script Ingestion Security

The receiver will not accept writes until you configure its script token.
Keep the token and raw run data private. See
[Deploy and configure Google Apps Script](docs/guides/initial-setup.md#2-deploy-and-configure-google-apps-script).

## Documentation

See the [documentation index](docs/README.md) for delivery contracts and
maintenance procedures.

## Third-Party Software

This overlay bundles `assets/3270-Regular.ttf` from
[rbanffy/3270font](https://github.com/rbanffy/3270font).
The complete attribution and license notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
