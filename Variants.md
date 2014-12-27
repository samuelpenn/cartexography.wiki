# Terrain Variants

Brain dump on new feature of terrain variants. Each terrain type can have multiple images associated with it, for example, there might be six different images for 'Mountain' terrain. Technically, there's no difference between these variants except for the image used. The purpose is to provide a bit more variety on the map - each image should look similar enough to be identifiable as the same terrain type, but different enough to look a bit more natural.

In the database, each map hex will have a terrainId (as before) plus a variant. Variant will default to zero (and (at least initially) most terrains will have only one image).

When painting a new terrain, the variant will be chosen pseudo-randomly out of those available. The same hex tile will always select the same random variant, but it will be possible to manually override it if desired.

Re-painting the same hex with the same terrain will result in no change in variant.

## Implementation (client)

If variant brush is +ve, then always paint with that variant.

If variant brush is -1, then keep the variant unchanged unless the terrain type is changing. If terrain type is changing, then select pseudo-random variant out of those available.