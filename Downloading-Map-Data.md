* Open quickmap (https://quickmap.lroc.asu.edu)
* Choose Lunar Globe and navigate to region of interest
* Go to Layers and analyse which layers will be relevant
* Go to Draw & Query Tool and select bounding box. Set max pixels and click on `Download Cube`
* Choose layers (For sure use WAC global mosaic, TerrainHeight, TerrainSlope and Rock Abundance) and download the resulting .tif file
* Analyse downloaded tif file with `python src/mapdata/analyse_geotiff.py path/to/file.tif`. The important output are the 'Layer names' since they show in which order the layers are in the tif file. Analyse them and use this information to create the .yaml file as described in the next point.
* Link to higher resolution pictures: ...
