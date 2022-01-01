This script requires the "Grid_10m.shp" shapefile. The path to this file has to be specified once within the script:
`
shp_dir <- "/home/manuel/Nextcloud/LELE_2021/QGIS/Shapefile"
shapefile_dir <- file.path(shp_dir, "Grid_10m.shp")
`
Once the path to the shapefile is specified, the randomisation is done from a terminal, by typing:
`$ Rscript /path/to/script/Randomise_plots.R B P`
where `B` and `P` have to be replaced by two integer values specifying the Block and Plot number.

The script will output a random subplot within the plot (the outermost subplots are excluded), as well as the coordinates of the corners of this subplot.