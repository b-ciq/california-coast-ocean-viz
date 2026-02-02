# Next Session - Ready to Run (UPDATED)

**Date:** 2026-02-01
**Status:** ✅ 3 Clean Working Notebooks

---

## Working Notebooks (Use These)

### 1. California Coast SST - Single Frame ✅
**Notebook:** `notebooks/california_coast_final.ipynb`

**Purpose:** High-quality single-frame SST visualization
**Date:** November 4, 2024
**Output:** `california_coast_2024_11_04_final_600dpi.png`

**Configuration:**
- Region: Full California Coast (32-42°N, 1100km)
- Resolution: 600 DPI (print quality)
- SST Colors: 10-band CIQ palette (navy → cyan, adjusted)
- Land: Quantic grey #ececed
- Bathymetry: 50-5000m contours (no labels)
- Topography: 500-3500m contours (no labels)

**Status:** ✅ Complete and working

---

### 2. California Coast SST - Daily Animation ✅
**Notebook:** `notebooks/california_coast_thermal_seasonal.ipynb`

**Purpose:** Full year daily SST animation
**Configuration:** `TIME_RESOLUTION = 'daily'` ✅ Updated

**Settings (Optimized):**
- Year: 2024
- Frames: 365 (every day)
- DPI: 72 (animation quality)
- Figure: 6×9 inches
- Grid: 4km resolution
- Interpolation: Linear
- Speed: ~30 sec/frame, ~3 hours total

**Data Requirements:**
- 66 dates cached (~2 GB)
- 299 dates to download (~9.3 GB)
- Total: ~11.4 GB SST data

**Output:**
- 365 PNG frames (~23 KB each, ~9 MB total)
- Location: `outputs/seasonal/`
- Video creation: ffmpeg (included in notebook)

**Status:** ✅ Ready to run (3 hour job)

---

### 3. Monterey Bay Bathymetry ✅
**Notebook:** `notebooks/monterey_bathymetry.ipynb`

**Purpose:** Flexible bathymetry visualization using 2m CSMP data

**Data Coverage:**
- Full extent: 36.529-36.695°N, -122.067 to -121.809°W
- Area: 23km × 18km (~421 km²)
- Resolution: 2 meters
- Depth range: -1,099m to +11m

**Configuration (Edit at top of notebook):**
```python
VIEW_TYPE = 'full_extent'  # or 'detail_zoom'

# For detail zoom:
ZOOM_CENTER_LAT = 36.60
ZOOM_CENTER_LON = -121.95
ZOOM_SIZE_KM = 5

CONTOUR_INTERVAL = None    # Auto: 10m (full) or 5m (zoom)
DPI = 600
SHOW_LAND = True
```

**View Types:**
- `full_extent`: Complete 23×18km with 10m contours
- `detail_zoom`: Focused 5×5km with 5m contours

**Output:** `monterey_{VIEW_TYPE}_{interval}m_{DPI}dpi.png`

**Status:** ✅ Ready to use

---

## Project Structure

```
catalina-ocean-viz/
├── notebooks/
│   ├── california_coast_final.ipynb              ✅ Single frame SST
│   ├── california_coast_thermal_seasonal.ipynb   ✅ Daily animation
│   ├── monterey_bathymetry.ipynb                 ✅ Bathymetry viz
│   ├── OLD_monterey_*.ipynb                      (archived attempts)
│   └── ...other experimental notebooks
├── data/
│   ├── monterey_bathy_2m.tif                     (167 MB, 2m bathymetry)
│   ├── bathymetry_california_srtm15plus.nc       (18 MB, regional bathy)
│   ├── sst_2024_*.csv                            (66 cached, ~2 GB)
│   └── ...
├── outputs/
│   ├── california_coast_2024_11_04_final_600dpi.png
│   ├── seasonal/                                  (animation frames)
│   └── monterey_*.png                             (bathymetry outputs)
└── NEXT_SESSION_READY.md                          (this file)
```

---

## Quick Start Commands

### Generate Daily Animation (3 hours)
```bash
cd /Users/bchristensen/Documents/GitHub/catalina-ocean-viz/notebooks
jupyter lab california_coast_thermal_seasonal.ipynb
# Run all cells
# Will download 299 SST files (~9.3 GB) + generate 365 frames
```

### Generate Monterey Full Extent Map
```bash
jupyter lab monterey_bathymetry.ipynb
# Ensure VIEW_TYPE = 'full_extent' in cell 2
# Run all cells (~2 minutes)
```

### Generate Monterey Detail Zoom
```bash
jupyter lab monterey_bathymetry.ipynb
# Change VIEW_TYPE = 'detail_zoom' in cell 2
# Adjust ZOOM_CENTER_LAT/LON if desired
# Run all cells (~1 minute)
```

---

## Data Sources

### SST (Sea Surface Temperature)
- **Source:** NOAA CoastWatch MUR SST
- **Resolution:** ~1km
- **Temporal:** Daily
- **URL:** `https://coastwatch.pfeg.noaa.gov/erddap/griddap/jplMURSST41.csv`

### Bathymetry (Detailed)
- **Source:** CSMP 2m Monterey Bay
- **File:** `monterey_bathy_2m.tif` (167 MB)
- **Coverage:** 36.53-36.70°N (northern Monterey Bay only)
- **Resolution:** 2 meters

### Bathymetry (Regional)
- **Source:** SRTM15+ via NOAA ERDDAP
- **File:** `bathymetry_california_srtm15plus.nc` (18 MB)
- **Coverage:** Full California coast
- **Resolution:** ~450m

---

## Known Limitations

### Daily Animation
- **Storage:** Requires ~9.3 GB free for SST data
- **Time:** ~3 hours to generate all 365 frames
- **Network:** Downloads ~9 GB data on first run

### Monterey Bathymetry
- **Coverage:** Only northern Monterey Bay (36.53-36.70°N)
- **Southern gap:** Data starts at 36.529°N (Point Lobos area)
- **If zooming south of 36.53°N:** Will show white/empty areas

---

## For Fuzzball Deployment

### Installation Requirements
```bash
# System dependencies (if not already installed)
sudo apt-get install libgeos-dev libproj-dev

# Python packages
pip install -r requirements.txt
```

**Key dependencies:**
- cartopy >= 0.22 (needs GEOS + PROJ system libraries)
- rasterio >= 1.3
- xarray >= 2023.10
- matplotlib >= 3.8
- scipy >= 1.11

---

## Next Actions

**Ready to run:**
1. ✅ Daily animation (if 9.3 GB storage + 3 hours OK)
2. ✅ Monterey full extent map (2 minutes)
3. ✅ Monterey detail zoom (1 minute, customize location)

**All notebooks tested and working.**

---

**Last updated:** 2026-02-01 18:45 PST
