# Instagram Carousel Grid Studio

A single-file browser tool for curating **large photo sets**, resolving **mixed aspect ratios** (portrait, square, landscape, and panoramics), and previewing **Instagram Carousels & 3:4 Profile Grids** before publishing. Import a folder of photos, generate numbered Contact Sheets for AI-assisted selection, arrange slides with per-slide fit modes (`Crop & Pan`, `Letterbox`, `Diptych Stack`, `Panorama Split`), verify composition guides and 3:4 grid safe zones, and export ready-to-post `.zip` archives.

**→ [https://hc2105.github.io/instagram-carousel-grid-studio/](https://hc2105.github.io/instagram-carousel-grid-studio/)**

Hosted via GitHub Pages. First visit loads Tailwind CSS, Google Fonts, `exifr`, and `JSZip`, and then the app runs entirely in your browser — no account, no login, no telemetry, and no photos ever leave your device.

## What it does

Four-step workflow, walked through in-app:

| Step | What you do | Output |
| ---- | ----------- | ------ |
| **0 — Import & Search** | Drop photos or an entire folder, search by filename, filter by assignment/ratio | Cached thumbnails & parsed EXIF metadata |
| **1 — Contact Sheets (Optional AI Selection)** | Bundle photos into `6×5` or `5×4` numbered boards | Downloadable `.jpg` / `.zip` sheets for AI agents |
| **2 — Arrange & Per-Slide Layout** | Drag photos into post buckets (up to 20 slides), choose per-slide fit & border colors | Mixed-ratio slides unified to one post ratio |
| **3 — Preview & Export** | Swipe the realistic Feed preview, inspect the 3:4 Profile Grid, export | Ready-to-upload `.zip` folders & `.json` project |

Extras shipped with the pipeline:

- **Contact Sheets for AI-Assisted Selection** — Instead of uploading 150+ individual high-resolution photos to an AI chat, click **Contact Sheets** to pack your loaded (or unassigned-only) photos into `6×5` (30 photos/sheet) or `5×4` (20 photos/sheet) grids. Each cell preserves the original aspect ratio without cropping and prints `#001 | filename [V/H/S ratio]`. Download the sheets (`.jpg` or `.zip`), upload them to an AI agent, and ask the agent to group photos by subject/building/vibe or recommend sequences by `#number` and filename—then use the **Search by filename** box in the library to locate and drag those exact photos into your posts.
- **Subject-First Post Buckets & Assignment Tracking** — Grouping is decoupled from aspect ratio so different shots of the same building or scene stay together in one Carousel (up to 20 slides). Photos added to any post automatically dim in the library with `✓ P1` badges so you always know what remains unassigned. Hold and drag slides in the post strip (or posts in the 3:4 grid) to reorder freely.
- **Per-Slide Mixed-Ratio Engine (`4:5`, `3:4`, `1:1`, `1.91:1`)** — Lock one master canvas ratio per post while adapting each slide independently:
  - **Crop & Pan**: Drag directly on the canvas and zoom (`1.0×–3.0×`).
  - **Letterbox**: Keep full landscape or `21.3:9` frames uncropped with adjustable padding, preset bar colors (`#FFFFFF`, `#000000`, `#121418`), custom color picker/Hex input, **Auto-Sample Edge Color**, and **Apply Color to Post**.
  - **Diptych Stack**: Stack two horizontal detail shots vertically inside one slide with independent Top/Bottom `Cover` or `Contain` framing, pan/zoom, split ratio, and divider gap.
  - **Panorama Split**: Split ultra-wide shots into `2`, `3`, or `4` seamless swipeable slides (`Seamless Crop` or lossless `Letterbox`) with dashed cut-line guides.
- **Composition Guides & Always-On 3:4 Grid Safe Zone** — Switch between **Rule of Thirds**, **Golden Ratio (Phi)**, **Center Crosshair**, and **Golden Triangles** rendered with dual-contrast strokes, plus an always-on **3:4 Profile Grid Safe Zone** overlay when using `4:5` or `1:1` canvases, and **Compare Original** to inspect uncropped edges.
- **Realistic Swipeable Feed & 3:4 Grid Preview** — Drag or swipe horizontally in the Feed preview with smooth transitions and edge resistance, or switch to the **3:4 Grid** tab to check how cover slides crop on Instagram's 3:4 profile grid.
- **EXIF Lightbox & Project Persistence** — Click any thumbnail to inspect full resolution alongside capture time, camera model, lens, focal length, aperture, shutter speed, and ISO. Save and reload `.json` project files across sessions, and export finished posts as `1080 px`, `1440 px`, or `2160 px` JPEG/PNG `.zip` bundles.

## Supported inputs

| Format | Browser Decode | EXIF Metadata | Supported |
| ------ | :------------: | :-----------: | :-------: |
| JPEG (`.jpg` / `.jpeg`) | yes | yes | **yes** |
| PNG (`.png`) | yes | limited | **yes** |
| WebP (`.webp`) | yes | limited | **yes** |
| AVIF (`.avif`) | yes | limited | **yes** |
| GIF (`.gif`, first frame) | yes | no | **yes** |

Camera RAW files (`.arw`, `.cr2`, `.cr3`, `.nef`) are not decoded natively by browsers; export them to JPEG from Lightroom or your photo editor before importing.

## Running it

```
# Just open the file
index.html
```

That's it. Chrome / Edge / Firefox / Safari all work. If you prefer serving over `http` locally:

```
# Optional, if you want a tiny static server
python -m http.server 8000
# then open http://localhost:8000/index.html
```

## File layout

This repo intentionally ships one self-contained app file. All UI, EXIF parsing, canvas rendering, and ZIP export logic live in `index.html`.

```
├── index.html
├── README.md
├── LICENSE
└── .gitignore
```

## Credits

Released by HC2105, 2026. Coded with Gemini.

> **Note:** This tool is **not** included in the Modding Tools Portal by HC2105 as it is unrelated to OMSI modding.
