Various notes to self...

# How to add new duties
1. Add duty name at appropriate location via QGIS (insert into duties)
2. Add duty mode and lid to duties_each via QGIS
3. Extract duty map(s) and georeference it(them)
4. Add duty map(s) extents to duty_maps_t (use extent2sql-duty.exe)
5. Run the Molestone for it
6. Create tiles for the dungeon using QGIS 2' QTiles; take dungeon name, make lower case, remove spaces, append difficulty if not regular
7. Move encounters to their actual location via QGIS
8. Change the duty_map for chests if necessary
9. Add trash drops

# How to add new Beast Tribe
1. Add currency to immaterials (name, icon).
2. Add beast tribe to beast_tribes (name, currency).
