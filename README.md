# LCStats Overlay

Show your Lethal Company stats on stream. [LCStats Relay](https://github.com/aoirint/lcstats_relay)
records each day's stats in Google Sheets, and the overlay displays your
summary in OBS.

## For overlay users

Follow [Initial setup](docs/guides/initial-setup.md) once, then
[run a session](docs/guides/run-a-session.md) to show your stats in OBS.

## Apps Script Ingestion Security

Relay needs a secret token to record stats in your spreadsheet. Keep the token
and the run spreadsheet private. See
[Deploy and configure Google Apps Script](docs/guides/initial-setup.md#2-deploy-and-configure-google-apps-script).

## Documentation

See the [documentation index](docs/README.md) for delivery contracts and
maintenance procedures.

## Third-Party Software

This overlay bundles `assets/3270-Regular.ttf` from
[rbanffy/3270font](https://github.com/rbanffy/3270font).
The complete attribution and license notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
