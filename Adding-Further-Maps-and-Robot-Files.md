The Lunar Planner uses YAML files for configuration of map data and Python files for robot parameters. This page provides instructions on how to create these for your project.

## Map Config Files

### Config Map Structure

The yaml file defines where to load the data for each of the needed layers. Each layer entry has the following parameters:

- `filename`: The path to the layer file.
- `layer`: The index of the layer within the file (starting from 1) for tif files with several layers.

Here's an example `aristarchus_imp.yaml` file:

```
map_layers:
  image:
    - filename: 'user_data/map_data/Aristarchus_IMP/pic.png'
  height:
    - filename: 'user_data/map_data/Aristarchus_IMP/hsr.tif'
      layer: 1
  slope:
    - filename: 'user_data/map_data/Aristarchus_IMP/hsr.tif'
      layer: 2
  rock_abundance:
    - filename: 'user_data/map_data/Aristarchus_IMP/hsr.tif'
      layer: 3
  science:
    - filename: 'user_data/map_data/Aristarchus_IMP/science_blurred.npy'
  banned:
    - filename: ''
```

More examples are located in folder `user_data/config_map`.

### Layer Explanation

In the `config_map.yaml` file, you can define multiple layer groups to organize your map data. Each layer group represents a specific type of data, such as:

- `image`: Image layer. Supported file formats: NumPy (.npy) or GeoTIFF (.tif). In case GeoTIFF, the parameter 'layers_to_load' should be set to the index of the layer which is to be used (e.g. the WAC layer).
- `height`: Height data layer. Supported file formats: NumPy (.npy) or GeoTIFF (.tif).
- `slope`: Slope data layer. Supported file formats: NumPy (.npy) or GeoTIFF (.tif).
- `rock_abundance`: Rock abundance data layer. Supported file formats: NumPy (.npy) or GeoTIFF (.tif).
- `science`: Scientific data layer. Supported file formats: NumPy (.npy) or GeoTIFF (.tif).
- `banned`: Banned areas or regions to exclude from the map. Supported file formats: NumPy (.npy).

## Robot Config Files

The robot.py file in the Lunar Planner project defines the energy and risk cost functions specific to the robot being used for path optimization. If you want to adapt the planner to work with a different robot, you need to modify the functions in this file according to the characteristics and capabilities of your robot. One example for a quadruped robot can be found in folder `user_data/config_robot`.

### Energy Cost Function: E_star()

The E_star() function calculates the approximated energy cost for traversing one edge of the path. It takes into account the slope, rock abundance, and distance walked.
To adapt this function for your robot:
1. Determine the coefficients that best represent your robot's energy consumption based on the slope and rock abundance. These coefficients can be obtained through experiments or simulations.
2. Update the coefficients in the energy cost calculation formula.

### Risk Cost Function: R_star()

The R_star() function calculates the crash risk for traversing one edge of the path. It considers the slope, rock abundance, and distance walked.
To adapt this function for your robot:
1. Determine the coefficients that best represent your robot's crash risk based on the slope and rock abundance. These coefficients can be obtained through experiments or simulations.
2. Update the coefficients in the crash risk calculation formula.

### Physical Value Conversion: get_physical_values_from_cost()

The get_physical_values_from_cost() function calculates the physical values (total energy and risk) from the energy and risk costs. It uses equations 13-15 from the referenced paper.
This function should work as-is for most robots if the same E_star and R_star calculation is applied. Otherwise please change equations 13 and 14 accordingly.

### Robot Limits: robot_limits()

The robot_limits() function defines the slope and rock abundance limits for the robot.
To adapt this function for your robot:
1. Update the smin, smax, rmin, and rmax values in the limits dictionary based on your robot's capabilities and limitations.

### Hard Constraint Check: check_hard_constraints()

The check_hard_constraints() function checks if the path should be discarded based on the energy cost exceeding a certain threshold.
To adapt this function for your robot:
1. Modify the threshold condition (g_score[0] >= np.inf) based on your robot's available energy reserve and any other constraints you want to impose.
Remember to thoroughly test the modified functions with your robot to ensure the path optimization works as expected.
If you have any questions or need further assistance, please refer to the project's documentation or reach out to the development team.

## Additional Resources

- [Downloading Map Data](https://github.com/leggedrobotics/lunar_planner/wiki/Downloading-Map-Data)
- [Map Preparation Scripts](https://github.com/leggedrobotics/lunar_planner/wiki/Map-Preparation-Scripts)

If you encounter any issues or have questions, please open an issue on the [issue tracker](https://github.com/leggedrobotics/lunar_planner/issues).