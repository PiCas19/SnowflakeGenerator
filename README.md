# Snowflake Generator

A Java Swing desktop application that generates snowflake patterns by applying geometric cuts to a triangle. Built as a first-semester school project (Module 306 — Realise a small IT project) at Scuola Arti e Mestieri / CPT Trevano-Canobbio.

---

## Overview

The application simulates the real-world process of folding paper and cutting a triangle to create a snowflake. Users place cut points on a triangle canvas, define polygonal cut shapes, and the app generates the resulting snowflake pattern in real time. The output can be exported as a PNG or SVG image.

**Project period:** September 6, 2019 – December 20, 2019
**Developer:** Pierpaolo Casati
**Supervisors:** Geo Petrini, Luca Muggiasca

---

## Features

- Interactive triangle canvas with click-to-add cut points
- Polygonal cut shapes applied to the triangle
- Live snowflake preview (bottom-right panel) updated on every click
- Full snowflake preview via the "Cut" button
- Export snowflake as **PNG** or **SVG** at 500px or 1000px
- Save and load cut-point templates via **CSV** files
- Home screen with "New" or "Open existing template" options
- File menu: New, Open, Save
- Resizable window with a minimum size of **1024x768 px**
- Triangle scales proportionally with the window

---

## Project Structure

```
SnowflakeGenerator/
├── src/
│   ├── Frame/
│   │   ├── MainFrame.java        # Home screen
│   │   ├── SnowflakeFrame.java   # Main cutting window
│   │   ├── SnowflakePanel.java   # Triangle canvas panel
│   │   └── LivePanel.java        # Real-time snowflake preview
│   ├── Shapes/
│   │   ├── SnowflakeTriangle.java  # Triangle model
│   │   └── CutPolygon.java         # Cut polygon logic
│   └── Image/                      # Application icons
├── lib/                            # Apache Batik libraries
├── Dist/                           # Compiled JAR + dependencies
│   └── SnowflakeGenerator.jar
├── Documentation/                  # Full project documentation
├── Journals/                       # Weekly development journals
└── Planning/                       # Gantt charts (planned/actual)
```

---

## Requirements

| Requirement | Detail |
|-------------|--------|
| Java Runtime | JRE 12 or higher |
| OS | Any platform supporting Java (Windows, macOS, Linux) |

---

## Getting Started

### Run the pre-built JAR

```bash
cd SnowflakeGenerator/Dist
java -jar SnowflakeGenerator.jar
```

### Build from source (NetBeans)

1. Open NetBeans 11.1 or later.
2. Open the project at the root folder.
3. Build and run (`F6`).

---

## How to Use

1. **Home screen** — choose **New** to start a fresh snowflake or **Open** to load a saved template.
2. **Cutting window** — left-click inside the triangle to place cut points. Points are connected automatically to form a polygon.
3. Press **Cut** to apply the cut and see the full snowflake preview.
4. Use the **Reset** button to remove all points and start over.
5. In the preview screen:
   - Save the cut template (CSV) with the **Save** button in the File menu.
   - Export the snowflake image using the **PNG** or **SVG** buttons (500px or 1000px).

---

## Data Format (CSV Template)

Each row in a saved template represents one cut polygon:

```
npoints; [xpoints]; [ypoints]
```

| Field | Description |
|-------|-------------|
| `npoints` | Number of vertices in the polygon |
| `xpoints` | X coordinates of the vertices |
| `ypoints` | Y coordinates of the vertices |

---

## Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| [Apache Batik](https://xmlgraphics.apache.org/batik/) | 1.12 | SVG image generation |

All Batik JARs are included in `Dist/lib/` and `lib/`.

---

## Known Limitations

- Real-time snowflake preview does not update live on every click (static preview only).
- The home screen does not display thumbnail previews of saved templates.
- There is no combo box to switch between different polygon types for cutting.
- Cut points cannot be moved or individually removed after placement.

---

## Future Improvements

- Movable cut points on the canvas
- Individual point removal
- Real-time snowflake generation on every click
- Thumbnail previews in the home screen
- Polygon-type selector combo box

---

## License

This project was developed for educational purposes as part of Module 306 at Scuola Arti e Mestieri / CPT Trevano-Canobbio. No license is applied.
