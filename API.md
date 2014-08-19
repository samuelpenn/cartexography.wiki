REST API
========

The API is split into two parts, the application API which provides full access to the back end, and the image API which provides read only access to map display. This split is designed to simplify security so that the read only API can be proxied through a firewall for public consumption.

Image API
---------

/image/{map}?x={x}&y={y}&w={w}&h={h}&s={s}

Display a map at the given coordinates, width and height, with the given tile size. The returned data is a PNG format image.