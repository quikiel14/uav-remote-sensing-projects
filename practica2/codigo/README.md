# Código de la Práctica 2 · NDVI por árbol, dron frente a Sentinel-2

Todo el análisis está en el cuaderno `Practica2_Ampatzidis.ipynb`, en orden y ya ejecutado (con resultados y figuras).

## Preparación

    pip install rasterio pyproj numpy scipy scikit-learn matplotlib pandas openpyxl

Junto al cuaderno, una carpeta `datos/` con:

- `NDVI_dron_02.tif`, `NDVI_dron_07.tif`, `NDVI_dron_10.tif` (NDVI exportado de Metashape a 0,1 m)
- `Centroide_Arboles_WGS84.kml` y `Limite_Parcela_Olivos.kml`

Las carpetas `s2/`, `fig/` y `resultados/` se crean al ejecutar.

## Pasos del cuaderno

| Paso | Qué hace | Resultado |
| --- | --- | --- |
| 1 | Descarga B04, B08 y SCL de Sentinel-2 (22/02, 17/07 y 05/10/2023) recortados a la parcela | s2/*.tif |
| 2 | NDVI de cada árbol: media en un círculo de 0,65 m alrededor del centroide | arboles.pkl |
| 3 | Comprueba la georreferenciación y corrige febrero (+3,5 m al norte) | arboles.pkl |
| 4 | NDVI de Sentinel-2, comparación con el dron a 10 m y efecto de la resolución | satelite.pkl |
| 5 | Friedman, Wilcoxon, Spearman, árboles bajos y zonas con k-means | estadistica.pkl |
| 6 | Figuras del informe | fig/*.png |
| 7 | Excel por árbol | resultados/NDVI_por_arbol_Practica2.xlsx |
