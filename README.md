# EventPlanner

A small web tool for planning the **NI Midwest & Northeast sales events**. It runs as a single HTML file. You place events on a US map, assign them to sellers, and see them in a quarterly or full fiscal-year calendar. The fiscal year runs **October–September**.

Current version: **1.11** (see the change log at the top of [salesevents.html](02_SRC/salesevents.html)).

## Getting started

1. Open [02_SRC/salesevents.html](02_SRC/salesevents.html) in **Chrome or Edge**. There's no build step or server.
2. Add a few events.
3. Click **Save as…** to create your data file (for example `events.json`). After that, **Save** writes to the same file.

An internet connection is needed to load the map and libraries from the CDN. If they fail to load, the app still works: pick the state from the list instead of the map.

## Features

### 1. Plan an event
- Pick a state by clicking it on the **US map** or choosing it from the **State** list. States that already have events are shaded.
- Required fields: **Seller**, **State**, **Event name** (up to 80 characters) and **Month** (YYYY-MM).
- Flags: **FM Supported** and **Tradeshow**.
- **+ Add details** (optional):
  - **Registration tracking**: a link to the tracking sheet.
  - **Registration link**: a link to the registration page.
  - **Description**: up to 500 characters.

  Links must be http(s). If you leave out the scheme, `https://` is added for you.
- After you add an event, the seller and state stay selected, so you can enter several events in a row quickly.

### 2. Events list
- Events are sorted by seller, then state, month and name.
- Each row shows the state badge in the seller's color, the tags, the seller, the month, and any registration links or description.
- **Edit** loads the event back into the form; click **Save changes** to apply or **Cancel** to stop. **×** removes the event.

### Data file (Save / Open)
- **Save as…** writes the events to a JSON file and makes it the data file.
- **Save** writes to the current data file. If there isn't one yet, it works like Save as….
- **Open file…** loads a different data file. It asks first if you have unsaved changes.
- **Reconnect** appears after a page reload when the browser needs your permission again to use the last file.
- Saving is **manual** (no autosave). A status bar shows the file name and whether there are **Unsaved changes**, and the browser warns you before closing the page with unsaved changes.
- Until you save, your changes are also kept as a backup in this browser (localStorage).
- In browsers without the File System Access API (for example Firefox and Safari), **Save** downloads a copy instead of saving in place.

### Import a received file and merge
- **Import received file…** loads an events file someone sent you and shows a preview. The preview counts the events, any repeats already in your list, and any invalid entries that were skipped. Nothing changes until you merge.
- **Merge into new file…** combines the received events with yours:
  - A **repeat** is an event with the same state, month and name (case and spacing are ignored).
  - Exact copies are skipped without asking.
  - For each repeat that differs, you choose **Overwrite with received** or **Discard (keep mine)**. You can apply one choice to all remaining repeats, or cancel the merge.
  - The result is saved to a new file (`events-merged.json` is suggested), which becomes your data file.

### 3. Calendar
- View **Q1** (Oct–Dec), **Q2** (Jan–Mar), **Q3** (Apr–Jun), **Q4** (Jul–Sep) or the **Full year**. Each tab shows how many events it has.
- Choose the **fiscal year** (FY26, FY27, …) from the list.
- There is one row per **seller + state**, so seller colors never mix, and one column per month.
- Event pills are drawn in the seller's color. *Italic* means **Tradeshow**, and a dashed border means **FM Supported**.
- Hover over or focus a pill to see a **details card** with the seller, state, month, tags, description and links. Click the pill (or press Enter) to pin the card so you can click its links. Press Esc or click outside to close it.
- **Export PNG** saves the current view (title, legend and the full grid) at 2x resolution, for example `FY27-Q1-events.png`.

## Sellers

| Seller      | Color          |
|-------------|----------------|
| Paul A      | Aqua green `#8FE3CF` |
| Sophronis M | Light blue `#A9D4F5` |
| Luis C      | Maize `#F6E27A` |
| Ken P       | Pastel orange `#FFC48C` |
| Jeff S      | Violet `#C9B3F2` |

Events whose seller isn't in this list appear as **Unassigned** (gray). To add or change sellers, edit the `SELLERS` object in the script section of [salesevents.html](02_SRC/salesevents.html). The order of the entries sets the display order.

## Data file format

The data file is a JSON array of events:

```json
[
  {
    "id": "m3x9k2-ab12cd34",
    "seller": "Luis C",
    "state": "Ohio",
    "name": "AI for Test — Lunch & Learn",
    "month": "2026-11",
    "fm": true,
    "trade": false,
    "regTracking": "https://example.com/tracking-sheet",
    "regLink": "https://example.com/register",
    "description": "Agenda, audience, speakers…"
  }
]
```

- `state` is the full state name (50 states plus District of Columbia).
- `month` uses the `YYYY-MM` format.
- `regTracking`, `regLink` and `description` are optional and are `""` when empty.
- Invalid entries are skipped when a file is loaded or imported.

## Browser support

| Browser       | Support |
|---------------|---------|
| Chrome / Edge | Full support, including saving in place to the data file |
| Others        | Everything works, but Save downloads a copy of the file |

## External dependencies

These load from `cdn.jsdelivr.net` at pinned versions:

- d3 7.9.0
- topojson-client 3.1.0
- us-atlas 3.0.1 (the state map data)
- html2canvas 1.4.1 (loads only on the first PNG export)

The Inter font loads from Google Fonts.

## Project structure

```
EventPlanner/
├── 01_Documentation/   Project notes (claude.md)
├── 02_SRC/
│   └── salesevents.html   The whole app: HTML, CSS and JavaScript
├── tasks/              Work plans (todo.md)
└── README.md
```
