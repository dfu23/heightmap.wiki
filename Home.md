# Welcome to the heightmap wiki!

This web based application is assuming that you are already somewhat familiar with NodeJS and the GDAL and that they are installed on your machine (also making the assumption of Linux here). As I mess with this it might get friendlier for others to work with and documentation may improve.

## Using the Geospatial Data Abstraction Library (GDAL)

For this project I am using the Shuttle Radar Topography Mission (SRTM) data. Downloaded the data set from NASA and then started looking at how to use that data to create a heightmap (RAW) for Unity 3D.

**Example for getting the elevation/height for a single point:**

`gdallocationinfo /path/to/data/srtm.hgt -wgs84 37.12345678 77.12345678`

This at least proves that I can get some sort of elevation data from SRTM but now I want to cut out a 500 meter square from the data. The SRTM data that I gathered was split up by geocell (1 degree by 1 degree) and is larger than what I want to use in Unity. If a coordinate is passed in then I just want to buffer by a 250 meter radius around that point and create a basic bounding box.

**Travel 250 meters directly north, south, east and west from a coordinate**

`geod +ellps=WGS84 +units=m -f "%.8f"`

`37.12345678 77.12345678 0d0'0.0 250`

`37.12345678 77.12345678 180d0'0.0 250`

`37.12345678 77.12345678 90d0'0.0 250`

`37.12345678 77.12345678 -90d0'0.0 250`

**Clip a raster by a bounding box**

`gdalwarp -te <x_min> <y_min> <x_max> <y_max> input.tif clipped_output.tif`