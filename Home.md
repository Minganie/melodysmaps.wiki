Various notes to self...

# How to add new duties
1. Add duty name at appropriate location via QGIS (insert into duties)
2. Extract duty map and georeference it.
3. Create tiles for the dungeon using QGIS 2' QTiles. Take dungeon name, make lower case, remove spaces, append difficulty if needed. Take 2's raster and create a sql out of it with raster2pgsql -a -s 3857 -F -n filename "name of the file_georeferenced.png" ffxiv.duty_map_rasters > path\to\file.sql 
4. Process that file with psql (inserts into duty_map_rasters trigger insert into duty_maps and compute coefficients)
5. Correct min/max values of x/y as seen on the game map
6. Run the Molestone for it
7. Move encounters to their actual location via QGIS
8. Change the duty_map for chests if necessary
9. Add trash drops

# How to add new Beast Tribe
1. Add currency to immaterials (name, icon).
2. Add beast tribe to beast_tribes (name, currency).
