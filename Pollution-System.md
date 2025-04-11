****Purpose of the Component****

Through the Pollution System, the region tracks pollution creation together with its spread across the entire area. The component shows environmental changes that result from industrial advancements while impacting ultimate health assessments in the region. 

****Data Storage and Maintenance****

All cells in the main grid store pollution data using integer values. The system does not employ a dedicated pollution grid as each main grid cell retains ownership of its specific pollution values. The pollution beliefs develop from industrial areas and are reduced by one level for each tier of distance beyond the source area. 

****Functionality of the Component****

The pollution system starts running after the completion of industrial updates during each time step. A BFS search algorithm from the component begins the pollution propagation process toward neighboring cells by using population data from industrial cells as the initial pollution value. A cell absorbs pollution when the value spread by other cells exceeds its current pollution status. The procedure achieves both authentic pollution prediction and protects against excessive accumulation. The simulation concludes by displaying the final pollution map together with the overall pollution value in the region.