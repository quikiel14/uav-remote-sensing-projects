# UAV Remote Sensing Projects

Two projects from the MSc in Geospatial Intelligence at UPM (Universidad Politécnica de Madrid), 2026.

**Author:** Angelos Ampatzidis

## 1. RPAS mission planning (`practica1`)

Flight design and regulatory analysis for two missions, planned in DJI FlightHub 2. The missions were planned, not flown.

| | Olive orchard (Cuenca) | University building (Madrid) |
|---|---|---|
| Goal | 5 cm NDVI orthoimage | 3D model, 6 mm GSD |
| Proposed drone | DJI Mavic 3M | DJI Matrice 400 + Zenmuse P1 |
| Height | 108 m AGL | 47.8 m AGL |
| EASA category | Open (A3) | Specific |

## 2. Tree-level NDVI: drone vs Sentinel-2 (`practica2`)

Vigour monitoring of 18,232 olive trees (10 ha) with three multispectral drone flights and Sentinel-2 images from 2023.

**Key results**
- Mean drone NDVI per tree rose from 0.818 (February) to 0.831 (July) and 0.848 (October).
- Only 46.5% of the trees kept the same vigour class on all three dates.
- 180 trees had unusually low NDVI on all three dates and should be checked in the field.
- At 10 m, Sentinel-2 agreed well with the drone in July and October (r = 0.92 and 0.87), but less in February (r = 0.64).
- Sentinel-2 is useful for zoning, but not for monitoring individual trees (r = 0.40–0.54).
- A 3.5 m shift in the February flight would have lowered mean NDVI by 0.14 if left uncorrected.

**3D point cloud of the olive grove, July flight** (15.5 million points, Agisoft Metashape)

![3D point cloud](practica2/figuras/Metashape_nube_puntos_julio.png)

<sub>Background map: Sentinel-2 cloudless by EOX IT Services GmbH, Mapzen</sub>

**Digital elevation model, July flight** (14 cm/pixel, 871–899 m)

![Digital elevation model](practica2/figuras/Metashape_DEM_julio.png)

**Drone NDVI per tree on the three dates** (winter, summer, pre-harvest)

![Drone NDVI per tree on three dates](practica2/figuras/F1_ndvi_arbol_dron.png)

**The same 80 × 80 m area: drone (0.1 m) vs Sentinel-2 (10 m)**

![Drone and Sentinel-2 resolution compared](practica2/figuras/F8_zoom_dron_vs_s2.png)

**Left: management zones (low, medium and high vigour). Right: NDVI change from winter to pre-harvest**

![Management zones and NDVI change](practica2/figuras/F7_zonificacion.png)

**NDVI histograms from Agisoft Metashape** (February, July, October; left side = soil, right peak = tree canopy)

![NDVI histograms from Metashape](practica2/figuras/Metashape_histogramas_NDVI.png)

**Drone vs Sentinel-2 NDVI at 10 m** (winter, summer, pre-harvest; dashed line = 1:1, red line = regression)

![Drone vs Sentinel-2 NDVI scatter plots](practica2/figuras/F4_dron_vs_satelite_10m.png)

**Limitation:** radiometric calibration differed between flights, and February used a different camera, so part of the change between dates may not come from the crop.

**Tools:** Agisoft Metashape, Python (rasterio, pandas, SciPy, scikit-learn, matplotlib)

The original drone rasters are not included because of their size. The reports are in Spanish.

## Resumen en castellano

Planificación de dos misiones con RPAS y análisis del NDVI de 18.232 olivos con dron y Sentinel-2.
