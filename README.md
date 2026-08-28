```
 _    ______  ______   ____                   __     __     _____ _
| |  / / __ \/ ____/  / __ \_________  ____  / /__  / /_   / ___/(_)___  ___  _____
| | / / / / / /_     / / / / ___/ __ \/ __ \/ / _ \/ __/   \__ \/ /_  / / _ \/ ___/
| |/ / /_/ / __/    / /_/ / /  / /_/ / /_/ / /  __/ /_    ___/ / / / /_/  __/ /
|___/\____/_/      /_____/_/   \____/ .___/_/\___/\__/   /____/_/ /___/\___/_/
                                   /_/
```
A multithreaded droplet sizing udf script for fluent. Sizes droplets via the floodfill method. Can be used at runtime or on pre-calculated data.

## Usage



## Example walkthrough

1. Copy the example folder to a machine with Fluent installed & added to PATH.
2. Build the model by running `fluent_setup.py` in the provided virtual environment. Using uv this would be:
```
uv run python -u fluent_setup.py
```
3. There should now be a fluent case & data file in the directory. The simulation can now be run with the command:
```
fluent 3ddp -i journal.jou -t<NUMBER_OF_CORES> -g
```
4. The simulation will run, creating a number of `.csv` files in the `droplets_data` subdirectory. These contain the volume, mass, centroid coordinates and velocity of every segmented section of the water phase at each timestep.
