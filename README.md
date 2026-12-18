# Daily Useful Studio

An all-in-one collection of **13 browser-local interactive web apps, visual planners, and technical explainers**—merged into a single portal (`index.html`) alongside every standalone `.html` file.

Zero backend, zero build step, zero external dependencies. Works offline in any modern browser and deploys instantly to Vercel or GitHub Pages.

## What's Inside (13 Tools)

| # | Tool | Standalone File | Category | Added | Summary |
|---:|---|---|---|---|---|
| 1 | **SunPath & Rooftop Solar Planner** | `sunpath-solar-planner.html` | Visual Planners | 2026-12-18 | Interactive 2D sun-path compass with real-length shadow casting, side-elevation panel tilt incidence & monthly rooftop kWh/savings estimator. |
| 2 | **Color & Contrast Kit** | `color-contrast-kit.html` | Utilities | 2026-12-17 | WCAG 2.1 contrast checker with one-click AA/AAA auto-fix, HEX/RGB/HSL/OKLCH converter, 50–950 shade ramp, color-vision lab & PNG/CSS export. |
| 3 | **CPU Scheduler & Gantt Lab** | `cpu-scheduler-lab.html` | Explainers & Dev | 2026-12-16 | Simulate FCFS, SJF, SRTF, Round Robin & Priority with live Gantt charts, Ready Queue & exam metrics. |
| 4 | **RoomSound Planner** | `roomsound-planner.html` | Visual Planners | 2026-12-15 | Interactive acoustic floorplan, first-reflection panel coordinates, Sabine RT60 reverb & axial room modes with Web Audio tone tests. |
| 5 | **Subnet & Packet Flow Lab** | `subnet-packet-lab.html` | Explainers & Dev | 2026-12-14 | IPv4 CIDR calculator, clickable 32-bit binary mask, equal subnet splitter & live 2D packet routing visualizer. |
| 6 | **DataForge Kit** | `dataforge-kit.html` | Utilities | 2026-12-13 | 100% browser-local CSV/TSV/JSON inspector, one-click data cleaner, column stats, quick chart & SQL/Markdown converter. |
| 7 | **LayoutCraft Lab** | `layoutcraft-lab.html` | Explainers & Dev | 2026-12-12 | Visual CSS Grid & Flexbox layout studio with Desktop/Tablet/Mobile viewport preview & clean CSS/HTML export. |
| 8 | **Wealth & EMI Lab** | `wealth-emi-lab.html` | Utilities | 2026-12-11 | SIP step-up compounding, loan EMI prepayment crushing & reverse goal planner with ₹/$ toggle and CSV export. |
| 9 | **Aperture & Lens Lab** | `aperture-lens-lab.html` | Visual Planners | 2026-12-10 | Live photography exposure, focal length compression, depth-of-field bokeh & top-down optical rangefinder simulator. |
| 10 | **Regex & Text Lab** | `regex-text-lab.html` | Utilities | 2026-12-09 | Live regex debugger with plain-English token breakdown, bulk text cleaner & side-by-side diff checker. |
| 11 | **SnapFrame & Image Kit** | `snapframe-image-kit.html` | Utilities | 2026-12-08 | 100% browser-local screenshot mockup studio, image compressor, format converter & resizer. |
| 12 | **DeskCraft Studio** | `deskcraft-studio.html` | Visual Planners | 2026-12-07 | Interactive 2D desk setup planner & side-elevation ergonomics visualizer for monitor, eye-line & posture checks. |
| 13 | **Espresso Craft 3D** | `espresso-craft-3d.html` | Explainers & Dev | 2026-12-07 | Interactive 2.5D espresso machine cutaway & extraction physics simulator with grind, pressure & brew ratio telemetry. |

## Features

- **Unified Portal (`index.html`)**: Launch any of the 13 tools from one hub with category filters, live search, `Ctrl+K` quick launcher, and top-dock app switching.
- **Standalone HTML Files**: Every tool is also included as its own self-contained `.html` file so you can open or share any tool directly (e.g. `/sunpath-solar-planner.html` or `/cpu-scheduler-lab.html`).
- **Light & Dark Mode**: Consistent warm paper-and-ink Light mode and Espresso Dark mode across every tool.
- **100% Browser-Local**: All calculations, canvas renders, audio tones, and PNG/CSV/CSS exports run locally in your browser.

## Run Locally

Download or clone this repository and double-click `index.html` (or any individual `.html` file) to open it in your browser.

## Deploy on Vercel

1. Import this repository in [Vercel](https://vercel.com/new).
2. Set **Framework Preset** to **Other** and **Root Directory** to `./` (leave Build Command and Output Directory empty).
3. Click **Deploy**.

## License

MIT License
