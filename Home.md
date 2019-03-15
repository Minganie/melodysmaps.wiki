Various notes to self...

# How to add new duties
1. Add duty name at appropriate location via QGIS (insert into duties)
2. Extract duty map and georeference it.
3. Take 2's raster and create a sql out of it with raster2pgsql -a -s 3857 -F -n filename "name of the file_georeferenced.png" ffxiv.duty_map_rasters > path\to\file.sql (Triggers will insert into duty_maps, compute coefficients)
4. Correct min/max values of x/y as seen on the game map
5. Run the Molestone for it
6. Move encounters to their actual location via QGIS
7. Change the duty_map for chests if necessary
8. Add trash drops
