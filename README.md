<p align="center"><img src="docs/icon.png" width="128" alt="GpsBridge icon"></p>

# GpsBridge

Windows app for u-blox GPS receivers (tested on a USB "G-Mouse" with an M10 chip): it reads the receiver on the serial
port, configures it to use **every constellation** (GPS, Galileo, BeiDou, GLONASS, QZSS, SBAS) and gives you a map,
diagnostics, coloured waypoints, GPX tracks and a live position in Google Earth. No driver to install.

The app interface is in Italian.

## Features

- **Automatic connection**: finds the port and the baud rate (4800-230400), reconnects if you unplug the cable, remembers the last port.
- **Receiver configuration** (u-blox M10, UBX-CFG-VALSET/VALGET): constellations (BeiDou on B1C so it can coexist with GLONASS),
  rate up to 10 Hz, dynamic model, NMEA sentences, UART baud rate. It reads first and writes only if something changes (no flash wear);
  if the receiver refuses a combination, it steps down by priority and shows what is really active. Best profile to RAM+BBR+flash in one click,
  reset to the u-blox defaults.
- **Map**: OpenStreetMap, OpenTopoMap, Esri satellite, with a disk cache (also works offline on areas already seen); position, live track, follow or free view.
- **Waypoints**: name, colour (11 colours), notes, altitude; create them from the current position, from typed coordinates (decimal, DMS, DDM) or by right clicking the map;
  edit, delete, import and export GPX, show in Google Earth.
- **Navigation**: pick a waypoint and see distance, bearing, how much to turn and time to arrival; dashed line on the map.
- **GPX tracks**: start, pause, resume, stop and save (the file is valid at every point, even if the app closes badly), load any GPX;
  statistics (distance, duration, moving time, average and top speed, ascent and descent, altitudes) and elevation profile.
- **Diagnostics**: fix, HDOP/PDOP/VDOP, satellites per constellation with SNR, sky plot, sentences per second, errors.
- **Google Earth**: "Open in Google Earth" opens a KML (NetworkLink) that Earth reloads every second from a small server on `127.0.0.1`:
  position, track and coloured waypoints, and the view follows you. No virtual COM port, no driver.
- **Updates**: at start it checks the GitHub [Releases](https://github.com/BadCactus634/GpsBridge/releases); if there is a new version it tells you and can download and install it in one click (SHA-256 check; can be turned off in the settings).
- **Light, dark or automatic theme** (like Windows): the light one is made for sunlight.
- **Units and formats**: metric, imperial or nautical; coordinates in decimal degrees, DMS, DDM or UTM.

## Requirements

Windows 10/11 x64, a u-blox GPS receiver with NMEA/UBX output on a serial port (USB). To build: .NET 8 SDK.
The map needs the **WebView2** runtime (already in Windows 11).

## Build and run

```powershell
dotnet build
dotnet test tests/GpsBridge.Core.Tests
dotnet run --project src/GpsBridge.App
# without a receiver: replays an NMEA file
dotnet run --project src/GpsBridge.App -- --replay tests/data/sample-multi-gnss.nmea
```

Installer (needs [Inno Setup 6](https://jrsoftware.org/isinfo.php)):

```powershell
powershell -File tools/build-installer.ps1   # creates installer/output/GpsBridge-setup.exe
```

To release a version: raise `Version` in `src/GpsBridge.App/GpsBridge.App.csproj`, update `CHANGELOG.md`, run the script,
then `gh release create vX.Y.Z installer/output/GpsBridge-setup.exe`. The app compares the release tag with its own version
and tells those who run an older one.

## Architecture

```
SerialSource (autobaud, reconnection)  ->  FrameSplitter (NMEA + UBX in the same stream)
    -> GnssState (fix, DOP, satellites)  -> GpxRecorder (incremental writing, pause)
                                         -> KmlServer  (http://127.0.0.1:8765, NetworkLink)
    -> UbxConfigurator / ReceiverController (VALGET/VALSET with ACK/NAK)
WaypointStore (JSON + GPX), GpxReader/TrackStats, GeoMath (distances, UTM, coordinate parsing), TileCache
```

`src/GpsBridge.Core` has no interface and is covered by xUnit tests (the flows are also tested with a fake receiver); `src/GpsBridge.App` is the WPF UI.
Settings are in `%AppData%\GpsBridge\settings.json`, waypoints in `waypoints.json`, tracks in `Documents\GpsBridge\Tracce`.

## Notes

- The IDs of the u-blox configuration keys were verified on a real receiver (ROM SPG 5.10, PROTVER 34.10). Other models or firmware may refuse some keys: the app says so.
- Receiving every constellation depends on how much sky is visible: indoors you see few.

## Security

See [SECURITY.md](SECURITY.md).

## Credits

Designed and developed by **Stefano Rossi**, [natmus.net](https://natmus.net), [@BadCactus634](https://github.com/BadCactus634).

## License

Non commercial use, [PolyForm Noncommercial 1.0.0](LICENSE): selling it or using it in commercial products needs the author's written permission. Third party components in [THIRD-PARTY.md](THIRD-PARTY.md).
