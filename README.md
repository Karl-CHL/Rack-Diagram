# Rack Diagram — Data Center Rack Visualization

A single-file, offline-capable rack visualization and inventory tool for data centers. Open `index.html` in any modern browser and start modeling your server rooms — no backend, no database, no build step, no network required.

## Features

### Visualization

- **2D rack elevation view** — racks laid out horizontally per row, with per-U grids, continuous multi-U device blocks, front/back flip, usage bars, and drag-and-drop device repositioning across racks.
- **3D data center view** — a pure CSS 3D scene with rotate / pan / zoom, x-ray mode, rack labels, preset camera angles (overview / front / top), and device status indicators.
- Zoom presets (50% / 75% / 100% / 125% / fit-to-window) and a low-resource rendering mode for large deployments.

### Management

- **Rooms → rack rows → racks → devices** hierarchy, all with create / edit / copy / move / delete operations.
- Standard 19-inch rack presets (42U 600×1000 up to 47U 600×1200) plus custom dimensions.
- 19 device types: servers, GPU/AI servers, switches, routers, firewalls, load balancers, storage, UPS, PDU, KVM, patch panels, blanking panels, and more.
- Rich device profiles: CPU (auto core calculation), memory, disks (auto raw capacity), GPUs, network modules, multiple network interfaces, power feeds (A/B PDU), OS/virtualization/BMC info, and switch-specific fields (role, ports, uplinks, stacking, PoE).
- Rack-level metrics: used/free U, utilization %, largest continuous free span, device count, estimated vs. maximum power.

### Data Integrity

- **U-position validation** — placement is rejected with a precise message when a device exceeds rack height or overlaps another device (front/back side aware).
- **Local alerts** — over-80%/full racks, power budget violations, faulted devices, warranties expiring within 30 days, missing management IPs, incomplete server specs, duplicate IPs / asset tags / serial numbers.
- **Undo / redo** for the last 50 operations, with full snapshots for destructive actions.
- Double confirmation for all delete / clear / overwrite operations.

### Data Portability

- Auto-save to `localStorage` with a debounced writer, plus manual save (`Ctrl/Cmd + S`).
- JSON export (current room or everything) and import with schema validation, data summary preview, and merge or replace modes — a failed import never touches existing data.
- `schemaVersion`-based migrations keep older exports loadable.

### Experience

- Global search across names, IPs, MACs, asset tags, serial numbers, owners, and more — results scroll and highlight the device in place.
- Filters by device type and status; live global statistics panel (U capacity, power capacity, device mix, operating status).
- Light / dark / system theme, Chinese / English UI, print-friendly output.
- Context menus, hover tooltips, and keyboard shortcuts (`Ctrl/Cmd+S` save, `Ctrl/Cmd+F` search, `Ctrl/Cmd+Z` / `Ctrl/Cmd+Shift+Z` undo/redo, `Delete` remove selected, `Esc` close dialogs).

## Quick Start

1. Download or clone this repository.
2. Double-click `index.html` (or open it in Chrome / Edge / Firefox / Safari).
3. A demo room is generated on first launch — edit it freely or delete it and create your own room, rack rows, and racks.

No installation, no server, no internet connection needed. All data stays in your browser's `localStorage`; use **Export** to back it up or move it to another machine.

## Tech Stack

- Vanilla HTML5 + CSS3 + JavaScript (ES2020), inline SVG icons.
- Zero dependencies, zero CDN, zero build tooling — the entire app is one `index.html`.
- The 3D view is implemented with CSS `transform-style: preserve-3d`; no WebGL required.

## Project Structure

```text
.
├── AGENTS.md      # Development guidelines (Chinese)
├── .gitignore
├── README.md
└── index.html     # The entire application (markup + styles + logic)
```

## Data Model

```text
ApplicationData
└── rooms[]
    └── rows[]        # rack rows / zones
        └── racks[]   # 19" racks with U capacity
            └── devices[]
```

Every entity carries a stable unique ID (`crypto.randomUUID()`), and the root object carries a `schemaVersion` for forward-compatible migrations.

## License

MIT
