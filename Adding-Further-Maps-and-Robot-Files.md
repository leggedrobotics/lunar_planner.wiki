# Create .yaml file for config_map

In the config_map all layers which will be used are listed. Each layer needs the following parameters:

* type: 'tif', 'npy' or 'image'
* filename: Path to the file which is being loaded
* description: A string or a list of strings which describes the layers of the file. For .npy files, currently only one-dimensional inputs are supported.
* layers_to_load: A list of which layers need to be loaded. If param is left empty, all layers are loaded. The first layer is specified with number 1. (check aristarchus_cp.yaml)

Examples are given in the `user_data/config_map` folder.

Special remarks for type 'image':

* The image file can be either a .png of the same extent as the given geotiff file or a specified layer of a .tif file. In case of the latter, the parameter 'layers_to_load' should be set to the index of the layer which is to be used.
