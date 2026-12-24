# Changelog

## 1.1.2 - 2026-12-24
- Updates: an installer without a SHA-256 from GitHub is refused instead of being run unverified.

## License - 2026-12-18
- License changed from MIT to PolyForm Noncommercial 1.0.0 (no commercial use, attribution required).

## 1.1.1 - 2026-11-16
- **Constellations**: the receiver (u-blox M10) can use at most 3 at once; with 4 enabled it fell back to GPS only. The app now reads the limit (UBX-MON-GNSS), enables GPS + Galileo + GLONASS (BeiDou only if you pick it instead) and explains it in Settings and Diagnostics.
- Map: if it opened after the first fix, the dot did not appear and the view stayed on Europe.
- The installer restarts the app with the user's permissions, not as administrator.

## 1.1.0 - 2026-11-16
First version polished for release.
- App icon, About screen with version, build date and credits.
- Update check on GitHub Releases at start (can be turned off): banner with "Download and install" (SHA-256 check, the app restarts by itself).
- Light, dark or automatic theme; more visible GPS dot; readable map scale.
- Only one copy of the app at a time; unexpected errors written to `%AppData%\GpsBridge\errori.log` instead of closing the app.
- Italian and English installer with icon, mutex, removal of "Start with Windows" on uninstall.

## 1.0.0 - 2026-11-16
First publication: automatic connection, configuration of every constellation, map with offline cache, coloured waypoints, navigation,
GPX tracks (start, pause, stop, load), diagnostics, live position in Google Earth through KML.
