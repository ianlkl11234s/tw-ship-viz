# Taiwan Ship Traffic

**Replay how ships moved through the waters around Taiwan.**

The map reads AIS signals (the position reports that ships broadcast) and plays them back over time. In the app it is called "Mini Taiwan - Waters", and the interface is in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/tw-ship-viz/issues)

This is an earlier experiment, and it has no public website. To see ships around Taiwan on a live map, use [Mini Taiwan Pulse](https://mini-taiwan-pulse.itsmigu.com/?lang=en) ([code](https://github.com/ianlkl11234s/mini-taiwan-pulse)).

## What you can do

- **Play ship tracks**: watch ships move, at 1x to 8x speed, or drag the timeline.
- **See where ships gather**: switch to a grid, hexagon or heat map view.
- **Filter**: by 10 ship types, such as fishing boats, cargo ships and tankers.
- **Follow one ship**: select it to see its track and keep the camera on it.
- **Find ports**: 277 ports, each with the circle used to detect a ship staying in port.
- **Change the look**: day or night map, and four color sets for tracks.

## Before you use it

- **No ship data is included.** You need your own.
- **Lines between points are estimates.** When you show one ship's track, a dashed line covers a signal gap of 4 to 8 hours. Longer gaps are left blank.
- **Some tracks are cut on purpose.** For example, when the speed is impossibly high or the line would cross Taiwan's main island.

Don't use this app for navigation or safety decisions.

## Where the data comes from

| Data | Source |
|---|---|
| Ship positions | AIS data from Taiwan's Maritime and Port Bureau |
| Ports | TDX (Ministry of Transportation and Communications) and the Ministry of Agriculture |
| Base map | CARTO |

## How it works

- **Cut tracks that can't be real**: joining raw points can draw ships across mountains. The script [starts a new track](scripts/generate_arrow.py) when the speed passes 45 knots, the line crosses land, or a ship has stayed in a port for more than an hour.
- **Fewer points for idle ships**: a stopped ship repeats almost the same position. The script [keeps only the slow points next to movement](scripts/generate_arrow.py), such as arriving and leaving.
- **Process more than fits in memory at once**: the script [handles one 10-minute step, then one ship, at a time](scripts/generate_arrow.py). It saves the result as Apache Arrow, a compact table format that the browser reads directly.
- **Smooth playback**: the track data stays on the graphics card, and [each frame changes only the current time](frontend/src/layers/trips.js). The other views [redraw only when the 10-minute step or your filter changes](frontend/src/main.js).
- **A heat map that fades instead of flashing**: the app keeps [two heat map layers](frontend/src/layers/heatmap.js). It loads the next step into the hidden one, then cross-fades.

## Run it on your computer

You need Python 3.12 or later, [Node.js](https://nodejs.org) 20 or later, and AIS files in your own Amazon S3 storage (or a compatible service). The scripts expect paths like `ship_ais/year/month/day/ship_ais_HHMM.json`. We don't share our storage. **Without data, the page stays on its loading screen.** The collector that fetches these positions is part of [GIS Data Collectors](https://github.com/ianlkl11234s/gis-data-collectors).

```bash
git clone --depth 1 https://github.com/ianlkl11234s/tw-ship-viz.git
cd tw-ship-viz
cp .env.example .env
pip3 install -r scripts/requirements.txt
python3 scripts/import_to_db.py --days 14
python3 scripts/optimize_db.py
python3 scripts/generate_arrow.py --days 14
uvicorn api.main:app --port 8000
```

Before the import step, put your storage settings in `.env`. Then open a second terminal in the same folder:

```bash
cd frontend
npm ci
npm run dev
```

Open http://localhost:3000.

Built with MapLibre GL JS, deck.gl, Apache Arrow, Vite, FastAPI and SQLite. For the data pipeline and deployment, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## License

This repository doesn't have a license yet. You can read the code, but please [ask first](https://github.com/ianlkl11234s/tw-ship-viz/issues) if you want to reuse it.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
