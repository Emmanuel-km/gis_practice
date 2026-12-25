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

<hr>

<hr>

# Practice 6

## Section 1: Base map and print layout

1. Open the Browser panel and scroll to XYZ Tiles.
2. Double-click OpenStreetMap to add it as a base map.
3. Move the OpenStreetMap layer below your own layers.
4. Choose Project, then New Print Layout, and enter a title.
5. Choose Add Item, then Add Map, and drag a rectangle on the page.
6. Choose Add Item, then Add Legend.
7. Choose Add Item, then Add Scale Bar.
8. Choose Add Item, then Add North Arrow.

## Section 2: Export the map

1. In the layout window, choose Layout, then Export as Image.
2. Name the PNG file and press Save.
3. Keep the resolution at 300 DPI and press Save again.
4. Choose Layout, then Export as PDF.
5. Name the PDF file and press Save.
6. Leave Create Geospatial PDF unchecked and press Save.

## Project files

- Practice 6 QGIS project file
- Practice folder with the project data
- Map layout (PNG)
- Map layout (PDF)


<hr>

<hr>

# Practice 7: Attribute Filtering and Raster Basics (QGIS)

## Objective
Filter vector data by its attributes and get started with raster elevation data.

## Part a: Attribute filtering
1. Copied the buildings layer from an earlier QGIS project into practice 7.
2. Right-clicked the layer and chose **Filter** to open the Query Builder.
3. Checked the values in the `building` field.
4. Applied this expression:

   ```sql
   "building" = 'school'
   ```

5. Clicked **Test**, then **OK**. The map then showed only schools.

## Part b: Raster elevation data (in progress)
A raster is a grid of cells, each holding one value, such as elevation.

- [x] Installed the SRTM Downloader plugin
- [x] Got an OpenTopography API key
- [ ] Download the SRTM elevation layer for the map area
- [ ] Complete a raster analysis example

## Tools
- QGIS
- OpenStreetMap data
- SRTM Downloader plugin
- OpenTopography

## Note
The API key is private and is not stored in this repository.