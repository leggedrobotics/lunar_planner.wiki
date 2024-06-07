# Run Scripts for map preparation (Optional)
If needed, I provide scripts to further preprocess or create more layers. 

* If several scientific layers are available, merge them into one tif file with `python src/mapdata/merge_tif_files.py /path/to/input_geotiff /path/to/output_npy` (please look at file to adapt the weights between the different map layers)
* If hand-labeled scientific interests are wished for, mark them on a map with `python src/mapdata/paint_map.py /path/to/input_geotiff /path/to/input_image_path /path/to/output_npy_path`. This needs a .png image of the area which can created from the downloaded .tif file with `python src/mapdata/create_map_image.py /path/to/input_geotiff /path/to/output_image_path`
* To create a gradient on this image, use `python src/mapdata/blur_map.py /path/to/input_npy_path /path/to/output_npy_path blur_radius minimal_value`
