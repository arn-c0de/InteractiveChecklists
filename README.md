<!-- Badges -->
<p align="left">
  <img src="https://img.shields.io/badge/license-CC--BY--NC--SA%204.0-lightgrey.svg" alt="License: CC BY-NC-SA 4.0" />

  <a href="https://github.com/arn-c0de/InteractiveChecklists">
    <img src="https://img.shields.io/badge/GitHub-arn--c0de%2FInteractiveChecklists-181717?logo=github" alt="GitHub" />
  </a>

  <a href="https://deepwiki.com/arn-c0de/InteractiveChecklists">
    <img src="https://img.shields.io/badge/DeepWiki-Project%20Docs-blueviolet?logo=book" alt="DeepWiki" />
  </a>

  <strong>APP</strong>
  <img src="https://img.shields.io/badge/version-1.0-blue.svg" alt="Version" />
  <img src="https://img.shields.io/badge/platform-Android-green.svg" alt="Platform: Android" />
  <img src="https://img.shields.io/badge/built_with-Jetpack%20Compose-orange.svg" alt="Jetpack Compose" />

  <br/>

  <strong>PYTHON TOOLS</strong>
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white" alt="Platform: Windows" />
  <img src="https://img.shields.io/badge/language-Python-3776AB?logo=python&logoColor=white" alt="Python" />
</p>

> **Current Development Status – Aviation Map & DataPad Features**  
(February 2026)
> 
> I'm currently **not actively working** on the Aviation Map, live DataPad / telemetry, or tactical units features, because I do **not have DCS World installed** right now and cannot verify / test > whether changes still work or break functionality.
> 
> The topic will **definitely be continued** in the future once I have a proper DCS test environment again.
> 
> If anyone is interested in actively contributing, testing, or submitting pull requests in the meantime → very welcome!  
> I will happily look at everything, review code / changes, and give feedback in English.
> 
> Thanks for your understanding and patience 🙏  
> o7



<div align="center">
	<a href="README.md">English</a> |
	<a href="/docs/ZH/README_zh.md">Chinese (Simplified)</a>
</div>

<div align="center">
	<a href="CHANGELOG.md">Changelog</a> |
	<a href="docs/EN/docnavigation.md">Documentation</a> |
	<a href="docs/EN/planning/roadmap.md">Roadmap</a> |
	<a href="SECURITY.md">Security Policy</a> |
	<a href="LICENSE">License</a> |
	<a href="CONTRIBUTING.md">Contributing</a> |
	<a href="COLLABORATORS.md">Collaborators</a>
</div>

<div align="center">
	<a href="THIRD_PARTY_LICENSES.md">Third-Party Licenses</a>
</div>

<p align="center">
	<a href="#quick-start">Quick Start</a> • <a href="#screenshots">Screenshots</a> • <a href="#demo-videos">Demo Videos</a>
</p>



# InteractiveChecklists

InteractiveChecklists is an Android application for viewing and interacting with Markdown and PDF checklists. It is built with Jetpack Compose and follows an MVVM-style architecture.
It is designed to be extensible with an interactive aviation map featuring live DCS data integration, tactical markers, and dynamic route and pattern calculation.
Runway heading–based approach visualization and real-time map updates enable enhanced situational awareness during flight operations.


> **Development status:** This repository is a development version and not an official release. The app is functional but under active development and may contain experimental features.

> **Note:** A preview APK for version 1.1 is planned. If you are not familiar with Android Studio or building apps from source, please wait for the official preview release to test the app.


**Table of Contents**

- [Features](#features)
- [Quick Start](#quick-start)
- [Screenshots](#screenshots)
- [Demo Videos](#demo-videos)
- [Developer Setup](#developer-setup)
- [Contributing](#contributing)
- [Support & Contact](#support--contact)
- [Acknowledgements & Credits](#acknowledgements--credits)
- [License](#license)



## Features

- **Unified File System:** Manage files from bundled assets and internal storage in a single hierarchical view.
- **Multilanguage Support:** The app supports English, German, Spanish, Simplified Chinese and Vietnamese. You can switch the language in the Settings menu. All UI text is available in English.
- **Multi-Tab System:** Open multiple documents (MD/PDF) with a scrollable tab bar, quick tab switcher, swipe navigation, and tab persistence.
- **PDF Viewer:** PDF viewer with annotations (draw/highlight/erase), pinch-to-zoom, page snapping, and color inversion.
- **Interactive Markdown Checklists:** Stateful checkboxes and collapsible sections for interactive checklists.
- **Tagging System:** Assign tags to files for filtering and organization.
- **QuickNotes:** Persistent notes powered by Room, with search, autosave, and markdown support.
- **Data Persistence:** Stores user preferences, annotations, shortcuts, tags, and open tabs locally.
- **Aviation Map (experimental):** OpenStreetMap-based map viewer with live aircraft position tracking from the DataPad stream. Adds a `MapViewer` tab showing aircraft position, heading, altitude and basic overlays — see [docs/EN/features/AVIATION_MAP_FEATURE.md](docs/EN/features/AVIATION_MAP_FEATURE.md) for details and configuration.
- **DataPad (experimental):** Live flight telemetry display (UDP) for DCS World. Streams aircraft telemetry to the app for realtime status and popup details — see [docs/EN/features/DATAPAD_FEATURE.md](docs/EN/features/DATAPAD_FEATURE.md) for full details and setup instructions.
- **Tactical Units Tracking (experimental):** Live tactical unit markers (aircraft, helicopter, ground, ship) on the map with real-time updates. Marker popups include **"Last seen"** timestamps and refresh snippets with speed/altitude. A **"Live Units Only"** filter (shows units seen in the last 10s) is synchronized between the list and the map. See [docs/EN/features/TACTICAL_UNITS_TRACKING.md](docs/EN/features/TACTICAL_UNITS_TRACKING.md) and [docs/EN/technical/README_ENTITY_TRACKING.md](docs/EN/technical/README_ENTITY_TRACKING.md) for setup and details.
- **MapDatabaseTools (Python):** A collection of Python utilities for receiving, decrypting (AES-GCM), and visualizing DCS flight telemetry. Includes a PySide6 GUI with an embedded OpenStreetMap/Leaflet map for live aircraft tracking, a marker database, and helper scripts to manage map assets. See `scripts/MapDatabaseTools/README.md` for usage and configuration.

- **Supported maps (marker DB):**

| Map | Status | Notes |
| --- | --- | --- |
| Caucasus | Supported | Marker set available in DB |
| Marianas | Supported | Marker set available in DB |
| Germany (CW) | Mostly Supported | Marker addition in progress |

---

## Roadmap

Planned features and long-term improvements are tracked in the [Roadmap](docs/EN/planning/roadmap.md).

---

## Quick Start

The checklist, PDF and notes features work out of the box. For **live DCS data** (DataPad, map, tactical units) you also need the DataPad Server on the PC running DCS:

1. **Windows:** run `scripts/DCS-SCRIPTS-FOLDER-Experimental/run_installer.bat`. The setup wizard installs Python dependencies, `Export.lua` and firewall rules.
2. **Start the server** in the GUI and click **Generate Token** to show a QR code.
3. **In the app:** Settings → DataPad → ON, then open the DataPad popup → Settings → **Scan QR Code**.

<p align="center">
	<img src="images/datapadserver_gui_main.png" alt="DataPad Server main window" width="300" />
	&nbsp;
	<img src="images/setup_datapad_setup_ip-server.png" alt="App DataPad setup with server IP and QR code" width="300" />
</p>

📖 **Full step-by-step guide with screenshots, troubleshooting and Linux/macOS CLI start:** [DataPad Quick Start](docs/EN/guides/QUICKSTART_DATAPAD.md)

---

## Screenshots

<table>
<tr>
<td align="center" width="33%"><img src="images/md_viewer.png" alt="Markdown viewer showing interactive checklists" width="240" /><br/><em>Interactive checklists</em></td>
<td align="center" width="33%"><img src="images/pdf_viewer.png" alt="PDF viewer with annotation tools" width="240" /><br/><em>PDF viewer with annotations</em></td>
<td align="center" width="33%"><img src="images/datapad.png" alt="DataPad live telemetry panel" width="240" /><br/><em>DataPad live telemetry</em></td>
</tr>
<tr>
<td align="center"><img src="images/map_tacmarker_live-data.png" alt="Live tactical markers on the map" width="240" /><br/><em>Live tactical markers</em></td>
<td align="center"><img src="images/map_pattern_calculator.png" alt="Landing pattern calculator" width="240" /><br/><em>Landing pattern calculator</em></td>
<td align="center"><img src="images/routeplanner.png" alt="Route planner with live preview" width="240" /><br/><em>Route planner</em></td>
</tr>
</table>

🖼️ **All screenshots:** [Screenshot gallery](docs/EN/SCREENSHOTS.md)

<a name="demo-videos"></a>
## Demo Videos 

<p align="center">
<a href="https://youtu.be/ecE6bdzyNwA"><img src="https://img.youtube.com/vi/ecE6bdzyNwA/0.jpg" alt="Carrier Landing Pattern – Live Tracking & Pattern Calculation Test (STATE App 1.0.19)" width="360" /></a> &nbsp;
<a href="https://youtu.be/V7vRuQvTFK8"><img src="https://img.youtube.com/vi/V7vRuQvTFK8/0.jpg" alt="Demo 1" width="360" /></a> &nbsp;
<a href="https://youtu.be/G5uiONmqxe0"><img src="https://img.youtube.com/vi/G5uiONmqxe0/0.jpg" alt="Demo 2" width="360" /></a>
</p>

> 📝 **NOTE**  
> This is a test recording to evaluate recording performance, tablet capture workflow, resolution settings, and overall system stability during DCS gameplay. Mission content and pacing are deliberately simple and functional.

---

## Developer Setup

Requires Android Studio and JDK 11+. Quick build:

```bash
git clone https://github.com/arn-c0de/InteractiveChecklists.git
cd InteractiveChecklists
./gradlew assembleDebug
```

📖 **Requirements, Android Studio setup and tests:** [Developer Setup](docs/EN/guides/DEVELOPER_SETUP.md)

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and workflow, and [COLLABORATORS.md](COLLABORATORS.md) for everyone who has contributed. For larger or breaking changes, please open an issue first to discuss design and scope.

Quick ideas: improve documentation, add tests, fix small UI/UX or accessibility issues, or [add a translation](docs/EN/technical/TRANSLATION_GUIDE.md).

All contributions are currently **unpaid and voluntary**. This is a **non-commercial** project without donations or sponsorship.

---

## Support & Contact

- Questions and help: [GitHub Discussions](https://github.com/arn-c0de/InteractiveChecklists/discussions)
- Bugs: open an issue. If possible, attach a **screenshot**, mark the affected area and describe what is wrong.
- Security-sensitive issues: follow [SECURITY.md](SECURITY.md).
- Documentation: [Documentation index](docs/EN/docnavigation.md)

---

## Acknowledgements & Credits

Thanks to all contributors and to the Jetpack Compose and Android open-source ecosystems used in this project.

<p>
<a href="https://github.com/arn-c0de" title="arn-c0de"><img src="https://github.com/arn-c0de.png?size=80" alt="arn-c0de" width="56" height="56" /></a>
<a href="https://github.com/Ferinjoque" title="Ferinjoque"><img src="https://github.com/Ferinjoque.png?size=80" alt="Ferinjoque" width="56" height="56" /></a>
<a href="https://github.com/Dawn3901" title="Dawn3901"><img src="https://github.com/Dawn3901.png?size=80" alt="Dawn3901" width="56" height="56" /></a>
<a href="https://github.com/drkaio7" title="drkaio7"><img src="https://github.com/drkaio7.png?size=80" alt="drkaio7" width="56" height="56" /></a>
<a href="https://github.com/khac88" title="khac88"><img src="https://github.com/khac88.png?size=80" alt="khac88" width="56" height="56" /></a>
<a href="https://github.com/NginxL" title="NginxL"><img src="https://github.com/NginxL.png?size=80" alt="NginxL" width="56" height="56" /></a>
</p>

See [COLLABORATORS.md](COLLABORATORS.md) for everyone's role, or the [GitHub contributors graph](https://github.com/arn-c0de/InteractiveChecklists/graphs/contributors).

## License

This project is licensed under CC BY-NC-SA 4.0. See [LICENSE](LICENSE).


> ---
> App Version: v1.0.26
> Last Updated: 2026-12-05
> ---

