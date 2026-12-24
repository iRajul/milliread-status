# MilliRead status

The MilliRead app reads `status.json` to learn the oldest app version that may still be used.

- `"minimumVersion": "1.0"` means no version is blocked.
- To make older versions update, raise the number, for example `"1.2"`. Versions below it show a "please update" screen.
- The app only blocks when the App Store already has that version or a newer one.

Change it only after the new version is live in every country.
