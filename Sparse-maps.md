# Sparse Maps

A sparse map is one in which most of the tile data is unset. For a 100x100 map, there are 10,000 tiles that need to be stored. For a 'world' map of 8000x4000 tiles, it's a total of 32 million tiles. If the majority of the map is low detail, or continuous areas of sea, then it makes sense to not have to store data for every single location, and then be able to 'fill in the blanks' on display.

For a sparse map, there is first a default terrain type, which is normally _ocean_. If no suitable terrain can be found, then this default is assumed.

The map is then divided into nested blocks of 10x10 and 100x100 in size. If a requested tile is null (i.e., it has not been set in the database), then the origin of the 10x10 is tried. If that doesn't exist, then the 100x100 is tried, and finally we fall back to the default.

e.g., if the tile 234,102 does not exist, then we try 230,100. If that doesn't exist, we try 200,100.

The trick is how we do this quickly.