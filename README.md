# Great-River-Road-Alternative-Fuel-Corridor-Analysis
1. Automated Data Backup & Workspace Setup to:
Dynamically resolves project directories using os.path.dirname(aprx.filePath) so the project runs cleanly on any machine without hardcoded paths.
Creates timestamped/protected backups of raw input data before executing geoprocessing tasks.
2. Tabular-to-Spatial Conversion & Schema Inspection
Converts NREL Alternative Fuels Data Center (alt_fuel_stations.csv) coordinates into a point feature class (XYTableToPoint).
Inspects field schemas via arcpy.ListFields to build accurate SQL queries (filtering string fuel codes vs. numeric EV_DC_Fast_Count).
3. Multi-Ring Buffer & Spatial Selection Pipeline
Uses nested loops and custom classes/functions to generate 1-mile, 5-mile, and 10-mile buffers around the Great River Road centerline.
Performs spatial selections (SelectLayerByLocation) for each fuel category and buffer distance, exporting clean subsets into a File Geodatabase.
4. Programmatic Map Production (arcpy.mp)
Automatically generates dedicated maps (aprx.createMap) for each fuel type and adds the corresponding buffered corridor and station layers (addDataFromPath).
5. Summary Reporting & Visualization
Extracts feature counts with arcpy.da.SearchCursor, writes summary tables using Python's csv module, and generates comparison charts with matplotlib.



Steps
1. Download this repository
2. Open Great_River_Road_Analysis.aprx in ArcGIS Pro (or launch Jupyter Notebook from the ArcGIS Pro Python environment).
3. Open Great_River_Road_Analysis.ipynb and run all cells sequentially.
4. Inspect the newly created maps inside the ArcGIS Pro Catalog pane, as well as the exported .csv and .png summaries in the outputs/ folder.

Data is too large to be stored here. Please copy and paste the link in your browser to view it in CyBox
https://iastate.box.com/s/40zmgcjweshakpc0lbh87hldcy0mmmt9
