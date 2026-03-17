# DIGIN — Mine Planning GIS

A comprehensive **web-based GIS platform** for mining operations. Combines automated grade classification, real-time orthomosaic tile streaming, mining progress tracking, and 3D block model slice plan rendering — all in one Leaflet.js-powered interface.

## Screenshots

<!-- Add screenshots to the /screenshots folder to display them here -->
![Grade Classified Slice Plan](screenshots/grade_classification.png)
![Orthomosaic Tile Overlay](screenshots/orthomosaic_overlay.png)
![Block Model Elevation Slice](screenshots/block_model_slice.png)
![Mining Progress Tracking](screenshots/progress_tracking.png)
![Layer Control Panel](screenshots/layer_control.png)

> _Place your `.png` screenshots in the `screenshots/` folder and update the filenames above._

---

## Features

### Grade Classification
Automatically classifies all mine blocks by mineral chemistry (MgO, SO3, LSF) and color-codes them on the map:

| Grade | Color | Logic |
|-------|-------|-------|
| **High** | Blue | MgO ≤ 7, SO3 ≤ 1.5, LSF > 125 |
| **Medium** | Green | MgO ≤ 7, SO3 ≤ 1.5, LSF 60–125 |
| **Low** | Yellow | MgO ≤ 7, SO3 ≤ 1.5, LSF ≤ 60 |
| **SubGrade** | Orange | MgO 7–15, SO3 ≤ 1.5 |
| **Waste** | Red | MgO > 15, SO3 > 1.5, or LSF ≤ 60 |

### Supported File Formats
- Shapefile (`.zip`)
- KML (`.kml`)
- Survey CSV (`.csv`) — with EPSG:32644 → EPSG:4326 coordinate transformation
- GeoJSON (`.geojson`)
- Orthomosaic GeoTIFF (`.tif`) — with Cloud Optimized GeoTIFF (COG) tile streaming

### Block Model Support
- Upload `rc.csv` or any block model file (up to 900k+ rows)
- Navigate elevation levels via interactive dropdown
- Per-elevation GeoJSON slices generated lazily and cached
- Canvas renderer for 11,000+ blocks without browser slowdown

### Orthomosaic Streaming
- 2GB+ aerial imagery displayed via tile-based streaming
- Auto-converted to Cloud Optimized GeoTIFF for fast web delivery
- Transparent nodata areas (basemap shows through)
- TiTiler tile server with 512MB GDAL cache

### Mining Progress Workflow
- Polygon drawing tool for spatial selection
- Multi-stage tracking: **Planned → In Progress → Blasted**
- Coordinate export (5-point sequences)
- Progress layers with visual hatch patterns

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python / Flask |
| Frontend | Leaflet.js, Turf.js, jQuery |
| Tile Server | TiTiler (FastAPI + uvicorn) |
| Geospatial | GeoPandas, Shapely, GDAL |
| Data Processing | Pandas (vectorized, 100x faster) |
| CRS | EPSG:32644 (UTM Zone 44N) → EPSG:4326 |

---

## Getting Started

### Prerequisites
- Python 3.9+
- Windows 10/11
- QGIS 3.40.7 LTR (for Shapefile/KML processing)
- 8GB RAM minimum (16GB recommended for large orthomosaics)

### Install & Run

**1. Install dependencies:**
```bash
pip install -r requirements.txt
```

**2. Start TiTiler (for orthomosaic support):**
```bat
run_titiler.bat
```

**3. Start the Flask app:**
```bash
cd App
python app.py
```

Open [http://localhost:5000](http://localhost:5000)

---

## Performance

| Feature | Optimization |
|---------|-------------|
| CSV processing | Vectorized bulk transformation — 100x faster |
| 11,000+ blocks | Canvas renderer prevents browser crashes |
| Orthomosaics | COG + GDAL 512MB cache, 80% fewer tile requests |
| Block model | Per-elevation lazy loading + client-side cache |
| Coordinates | 8 decimal places (sub-centimeter precision) |

---

## Project Structure

```
DIGIN-Mine-Planning-GIS/
├── App/
│   ├── app.py                  # Main Flask application
│   ├── grade_classification.py # Grade rules engine
│   ├── process_csv.py          # Survey CSV processor
│   ├── process_block_model.py  # Block model processor
│   ├── process_grid.py         # Shapefile processor
│   ├── process_kml.py          # KML processor
│   ├── cog_converter.py        # GeoTIFF → COG converter
│   ├── templates/index.html    # Frontend HTML
│   └── static/                 # CSS + JS assets
├── titiler_server.py           # TiTiler tile server
├── run_titiler.bat             # TiTiler startup
├── requirements.txt
├── screenshots/                # Project screenshots (portfolio)
└── README.md
```

---

## License

Internal project — InstaDigIN / UTCL.

---

> **Note:** This repository is a portfolio showcase. Source code is proprietary (InstaDigIN / UTCL internal project). For inquiries, reach out via [planwithdata.github.io](https://planwithdata.github.io).
