practice 1 : map layout of the whole world
practice 2: open street map 
practice 3: shape file of Kenya subdivided into counties

<hr>

<hr>

# Practice 4: CRS and EPSG in QGIS

## Key ideas

- A **CRS** (coordinate reference system) ties coordinates to real places on Earth.
- **EPSG** is the code for each CRS.
- **EPSG 4326** is WGS 84, in degrees.
- **EPSG 3857** is Pseudo-Mercator, used by web basemaps like OpenStreetMap.
- **EPSG 32737** is WGS 84 / UTM zone 37S, in meters, good for Juja.
- The **project CRS** controls display. QGIS reprojects on the fly, and the file only changes when you export it.
- The OpenStreetMap basemap is raster tiles, so you can't export or measure it. You need a vector layer.

### EPSG quick reference

| EPSG code | Name | Units | Notes |
|-----------|------|-------|-------|
| 4326 | WGS 84 | degrees | Global geographic CRS |
| 3857 | Pseudo-Mercator | meters | Web basemaps (OpenStreetMap) |
| 32737 | WGS 84 / UTM zone 37S | meters | Good for Juja |

## Steps

1. Click the EPSG code at the bottom right of QGIS.
2. Search `32737`, pick **WGS 84 / UTM zone 37S**, then **Apply** and **OK**.
3. Right-click a layer → **Properties** → **Information**, and read the coordinate system line.
4. Download the Kenya constituencies shapefile (Admin 2) from the Humanitarian Data Exchange and unzip it.
5. **Layer** → **Add Layer** → **Add Vector Layer**, pick the `.shp` file, then **Add**.
6. Right-click the layer → **Export** → **Save Features As**. Set the CRS to `32737`, name the file, then **OK**.
7. **Vector** → **Geometry Tools** → **Add Geometry Attributes**. Pick the 32737 layer and **Run**.
8. Open the new attribute table, find **Juja** (code `113`), and read the area column.

## Result

Juja measured about **324 square kilometers**, close to the official **326 to 345**.

## Troubleshooting

- QuickOSM can fail with Overpass errors. Wait and retry, or use a ready-made shapefile.



