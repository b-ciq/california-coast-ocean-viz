# California Coast Ocean Visualization

High-resolution oceanographic visualizations of the California coast, combining sea surface temperature data with detailed bathymetry.

## Features

### 1. California Coast SST Visualization
- **Single-frame maps**: High-resolution (600 DPI) sea surface temperature visualizations
- **Daily animations**: Full-year thermal progression (365 frames)
- **Custom color palette**: CIQ-inspired ocean colors with Quantic design system integration
- **Coverage**: Full California coast (32-42°N, ~1,100 km)

### 2. Monterey Bay Bathymetry
- **Ultra-high resolution**: 2-meter bathymetry data
- **Flexible views**: Full extent (23×18 km) or customizable detail zoom
- **Submarine features**: Monterey Canyon system, reefs, and pinnacles
- **Depth range**: Surface to -1,099 meters

---

## Example Outputs

**California Coast SST (November 4, 2024)**
- 10-band discrete color palette
- Bathymetry contours (50-5000m)
- Land topography (500-3500m)

**Monterey Bay Bathymetry**
- 2m resolution seafloor mapping
- 5-10m contour intervals
- Complete submarine canyon system

---

## Quick Start

### Installation

**System dependencies (Linux/macOS):**
```bash
# Ubuntu/Debian
sudo apt-get install libgeos-dev libproj-dev

# macOS
brew install geos proj
```

**Python packages:**
```bash
pip install -r requirements.txt
```

### Usage

**1. Generate Single-Frame SST Map**
```bash
jupyter lab notebooks/california_coast_final.ipynb
# Run all cells → outputs/california_coast_2024_11_04_final_600dpi.png
```

**2. Generate Daily Animation (365 frames)**
```bash
jupyter lab notebooks/california_coast_thermal_seasonal.ipynb
# Run all cells → outputs/seasonal/ (365 frames, ~3 hours)
```

**3. Generate Monterey Bathymetry Map**
```bash
jupyter lab notebooks/monterey_bathymetry.ipynb
# Configure VIEW_TYPE at top: 'full_extent' or 'detail_zoom'
# Run all cells → outputs/monterey_*.png
```

---

## Data Sources

### Sea Surface Temperature
- **Source**: NOAA CoastWatch MUR SST
- **Resolution**: ~1 km
- **Temporal**: Daily
- **API**: https://coastwatch.pfeg.noaa.gov/erddap/griddap/jplMURSST41.csv

### Bathymetry (High-Resolution)
- **Source**: CSMP 2m Monterey Bay Survey
- **Resolution**: 2 meters
- **Coverage**: Northern Monterey Bay (36.53-36.70°N)
- **Depth**: -1,099m to +11m

### Bathymetry (Regional)
- **Source**: SRTM15+ (via NOAA ERDDAP)
- **Resolution**: ~450 meters
- **Coverage**: Full California coast
- **Depth**: -8,000m to +4,000m

---

## Project Structure

```
catalina-ocean-viz/
├── notebooks/
│   ├── california_coast_final.ipynb              # Single-frame SST
│   ├── california_coast_thermal_seasonal.ipynb   # Daily animation
│   └── monterey_bathymetry.ipynb                 # Bathymetry mapping
├── data/
│   ├── monterey_bathy_2m.tif                     # 2m bathymetry (167 MB)
│   ├── bathymetry_california_srtm15plus.nc       # Regional bathymetry
│   └── sst_2024_*.csv                            # Daily SST data (cached)
├── outputs/
│   ├── california_coast_*.png                    # SST visualizations
│   ├── monterey_*.png                            # Bathymetry maps
│   └── seasonal/                                 # Animation frames
├── docs/                                         # Documentation
├── requirements.txt                              # Python dependencies
└── README.md                                     # This file
```

---

## Requirements

### Python Packages
- **Core**: numpy, scipy, pandas
- **Geospatial**: cartopy, rasterio, xarray
- **Visualization**: matplotlib
- **Data**: requests, netCDF4

See `requirements.txt` for complete list with versions.

### System Requirements
- **Storage**: ~12 GB for full daily animation data
- **Memory**: 2-4 GB RAM
- **Time**:
  - Single frame: ~2 minutes
  - Daily animation: ~3 hours (365 frames)
  - Bathymetry map: ~1-2 minutes

---

## Configuration

### California Coast SST

**Color Palette** (`california_coast_final.ipynb`):
```python
OCEAN_COLORS = [
    '#003366',  # Deep Navy Blue (8-10°C)
    '#004C8C',  # Dark Blue (10-12°C)
    ...
    '#0AC7B5',  # Bright cyan (22-24°C)
]
```

**Animation Settings** (`california_coast_thermal_seasonal.ipynb`):
```python
TIME_RESOLUTION = 'daily'  # 'daily', 'weekly', or 'monthly'
DPI_ANIMATION = 72         # Output resolution
GRID_RES = 0.04            # 4km grid spacing
INTERP_METHOD = 'linear'   # Interpolation method
```

### Monterey Bathymetry

**View Configuration** (`monterey_bathymetry.ipynb`):
```python
VIEW_TYPE = 'full_extent'   # or 'detail_zoom'
ZOOM_CENTER_LAT = 36.60     # Zoom center (if detail_zoom)
ZOOM_CENTER_LON = -121.95
ZOOM_SIZE_KM = 5            # Zoom window size
CONTOUR_INTERVAL = None     # Auto: 10m (full) or 5m (zoom)
```

---

## Known Limitations

### SST Animation
- **First run**: Downloads ~9.3 GB of SST data (299 files)
- **Subsequent runs**: Uses cached data (~2 GB already downloaded)
- **Generation time**: ~3 hours for 365 daily frames

### Monterey Bathymetry
- **Coverage**: Limited to northern Monterey Bay (36.53-36.70°N)
- **Southern boundary**: Data starts at 36.529°N (near Point Lobos)
- **Zoom limitations**: Areas south of 36.53°N will show gaps

---

## Design Integration

This project uses elements from:
- **CIQ Brand Colors**: Ocean palette inspired by brand guidelines
- **Quantic Design System**: Land color (`#ececed` - gray-dark-mode-200)

---

## Technical Details

### SST Processing
1. Download daily data from NOAA ERDDAP API
2. Interpolate to regular grid (4km resolution for animation)
3. Apply discrete 10-band color mapping
4. Overlay bathymetry/topography contours
5. Render to PNG (72-600 DPI)

### Bathymetry Processing
1. Load 2m CSMP bathymetry (UTM projection)
2. Reproject to WGS84 (lat/lon)
3. Extract view region (full extent or zoom)
4. Generate contours at specified intervals
5. Add coastline from GSHHG (full resolution)
6. Render to PNG (600 DPI)

---

## Contributing

This is a personal research/visualization project. If you find bugs or have suggestions, feel free to open an issue.

---

## License

Data sources have their own licenses:
- **NOAA SST**: Public domain (U.S. government)
- **CSMP Bathymetry**: Check with CSUMB for usage terms
- **SRTM15+**: Public domain

Visualization code: Use freely, attribution appreciated.

---

## Contact

For questions about data sources or methodology, see `docs/` folder for detailed documentation.

---

**Last Updated**: February 2026
