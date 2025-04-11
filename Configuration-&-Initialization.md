Configuration & Initialization
Purpose
This component loads simulation parameters and the initial city map, preparing the data structures needed for simulation.

Data Storage & Maintenance
Stores the grid as a 2D array of Cell structs.

SimulationConfig struct holds time steps, refresh rate, and file paths.

Grid elements are organized row by row for easier spatial analysis.

Reads simulation config from file.

Parses CSV to build the city grid.

Outputs initial region state (time step 0).

Prepares the simulation loop for future steps.