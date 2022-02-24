The MBZIRC simulation environments exposes a few parameters that allow users to configure and test with different environment conditions.

## Sea state

The magnitude of waves in the simulation environment can be changed to simulate different [sea states](https://en.wikipedia.org/wiki/Sea_state). The default condition is sea state 1.

A script is provided in the source code for changing the sea state of the simulation environment. 

1. Navigate to the `mbzirc/mbzirc_ign/scripts` directory and run the `set_sea_state.sh` script:

    ```
    # set sea state to 2
    ./set_sea_state.sh 2
    ```

    This updates the local copy of model and world files, and increases the amplitudes of the waves in the simulation environment. The USV and vessels in the ocean will all be affected.

1. You will then need to install the files for them to take effect:

    ```
    colcon build --merge-install --cmake-clean-cache --packages-select mbzirc_ign
   ```
    See the [README.md](https://github.com/osrf/mbzirc) file for instructions on building the workspace.



## Wind

## Dust Storm

