# driveviewer

Drive Test Viewer: one self-contained web page for looking at Signal Probe drive files. Open it at [jdlee77.github.io/driveviewer](https://jdlee77.github.io/driveviewer/), or download `index.html` and double-click it to open it in Edge or Chrome. There is nothing to install.

Drives are opened from your own computer with **Open Drive Library folder** or **Open drive files** (or by dropping drive ZIPs on the page) and never leave it. The only thing the page fetches from the internet is the U.S. Geological Survey's background map.

## Try it with sample data

[`sample/SAMPLE-Interstates.zip`](sample/SAMPLE-Interstates.zip) holds 36 made-up drives (about 29 hours) along real Interstates for T-Mobile, Verizon and AT&T. **The roads are real; the signal is invented.** It is not real coverage: don't quote it or mix it with real drives.

1. Download the ZIP (open it here, then **Download raw file**). Don't unzip it.
2. In the viewer, choose **Open drive files** and pick it.
3. Choose **Hex map** and a carrier. Reading every drive takes about a minute the first time.

The roads come from the U.S. DOT National Highway Planning Network (public domain). More in [`sample/README-SAMPLE-DATA.txt`](sample/README-SAMPLE-DATA.txt).

## About this build

| | |
|---|---|
| Version | 0.11.1 |
| Built | Dec 10, 2026, in the Signal Probe project |

The page is built in the Signal Probe project and copied here as it is. To update it, replace `index.html` with a newer build and update the table above.

It carries two open-source libraries inside it, whose licences are in `licenses/`: [Leaflet](https://leafletjs.com) 1.9.4 (BSD-2-Clause) and [h3-js](https://github.com/uber/h3-js) 4.5.0 (Apache-2.0).
