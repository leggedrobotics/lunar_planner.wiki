This page provides a step-by-step guide on how to download map data for the Lunar Planner using QuickMap.

#### Step 1: Open QuickMap

Open the QuickMap website at [https://quickmap.lroc.asu.edu](https://quickmap.lroc.asu.edu).

#### Step 2: Choose Lunar Globe and Navigate to Region of Interest

1. Choose the Lunar Globe view from the available options.
2. Navigate to the region of interest on the lunar surface.

<img src="https://github.com/leggedrobotics/lunar_planner/assets/153094227/352c2d57-a317-4e21-a09e-bdd9e736b5f9" width="800">

#### Step 3: Select Bounding Box

1. Go to the Draw & Query Tool in QuickMap.
2. Select the Bounding Box option and draw a polygon on the image.

<img src="https://github.com/leggedrobotics/lunar_planner/assets/153094227/b47e57db-2de6-4b3e-9a47-3a8b7d51bb02" width="800">

#### Step 4: Analyze Layers

1. Go to the Layers section in QuickMap.
2. Analyze which layers will be relevant for your mission planning.

<img src="https://github.com/leggedrobotics/lunar_planner/assets/153094227/d0ce5bb5-bc51-4e33-b86f-c8cadcc7970f" width="800">

#### Step 5: Choose Layers and Download

1. Set the maximum number of pixels for the download (usually 256x256).
2. Click on the "Download Cube" button.
3. In the download dialog, choose the desired layers for your map data. Make sure to include the following layers:
   - WAC Global Mosaic
   - TerrainHeight
   - TerrainSlope
   - Rock Abundance
4. Click on the download button and download the GeoTIFF file.

<img src="https://github.com/leggedrobotics/lunar_planner/assets/153094227/11949e69-9ff1-41c3-bb34-92bb258b8376" width="800">

#### Step 6: Analyze Downloaded GeoTIFF File

1. Use the `analyse_geotiff.py` script to analyze the downloaded GeoTIFF file:

`python src/mapdata/analyse_geotiff.py path/to/file.tif`

2. The script will output the layer names in the order they appear in the GeoTIFF file.
3. Analyze the layer names and use this information to create the configuration YAML file as described in the [Adding Further Maps and Robot Files](https://github.com/leggedrobotics/lunar_planner/wiki/Adding-Further-Maps-and-Robot-Files) page.

#### Optional: Higher Resolution Image

If you want to plan on a higher resolution satellite image, check out [Nasa Trek API](https://trek.nasa.gov/tiles/apidoc/trekAPI.html?body=moon) to see if this is available for your region of interest.

It's important to have this image in the same longitude-latitude extent as the downloaded satellite data. We will soon provide a script to do that automated.

## Additional Resources

- [QuickMap User Guide](https://quickmap.lroc.asu.edu/pages/help)
- [Adding Further Maps and Robot Files](https://github.com/leggedrobotics/lunar_planner/wiki/Adding-Further-Maps-and-Robot-Files)

If you encounter any issues or have questions, please open an issue on the [issue tracker](https://github.com/leggedrobotics/lunar_planner/issues).