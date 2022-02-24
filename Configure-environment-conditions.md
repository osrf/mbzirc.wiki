The MBZIRC simulation environments exposes a few parameters that allow users to configure and test with different environment conditions.

## Sea state

The magnitude of waves in the simulation environment can be changed to simulate different [sea states](https://en.wikipedia.org/wiki/Sea_state). The default condition is sea state 1.

A convenient script is provided in the source code to help set various parameter for changing the sea state of the simulation environment. 
Two conditions are affected by changing the sea state:
* wave amplitudes
* wind magnitude

To change the sea state in your local simulation files:

1. Navigate to the `mbzirc/mbzirc_ign/scripts` directory and run the `set_sea_state.sh` script:

    ```
    # set sea state to 2
    ./set_sea_state.sh 2
    ```

    The script updates the amplitudes of the waves and magnitude of wind in the local copy of the simulation world and model files.

1. You will then need to install the files for them to take effect:

    ```
    colcon build --merge-install --cmake-clean-cache --packages-select mbzirc_ign
   ```
    See the [README.md](https://github.com/osrf/mbzirc) file for instructions on building the workspace.

1. To verify the changes, you can run the [simple demo example](https://github.com/osrf/mbzirc/wiki/Running-the-Demo). You should notice a few differences:
    * The USV and the target vessel in the water will have slightly larger oscillating motion due to larger wave amplitude. 
    * The USV and the target vessel will also drift faster in X direction due to the increase in wind magnitude.
    * The UAVs, when hovering, will also be affected by wind and drift in X direction.


## Dust Storm

