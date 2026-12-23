# Third party components

- **Leaflet** 1.9.4 (BSD-2-Clause), copied into `src/GpsBridge.App/Assets/map/`. (c) Volodymyr Agafonnikov, Leaflet contributors.
- **Microsoft.Web.WebView2** (Microsoft Software License Terms) and **System.IO.Ports** (MIT), from NuGet.
- Map tiles: (c) **OpenStreetMap** contributors (ODbL), **OpenTopoMap** (CC-BY-SA), **Esri World Imagery**.
  The app downloads them one at a time while the map is used and caches them; no bulk downloads.
  Respect their terms of use, in particular the
  [OpenStreetMap tile usage policy](https://operations.osmfoundation.org/policies/tiles/).
