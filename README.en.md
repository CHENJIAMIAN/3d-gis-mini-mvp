[中文](./README.md)

# 3D GIS Mini MVP (2h)

A deliverable minimum viable 3D GIS prototype built in two hours:

- A Cesium 3D globe scene
- Shanghai locations for logistics and energy
- Layer visibility controls
- Automated inspection flight
- Estimated total route distance

## Run Quickly

### Option 1: Open Directly

Open index.html in a browser. Some browser security policies can restrict local resources.

### Option 2: Local Static Server

~~~bash
python3 -m http.server 8080
~~~

Then open http://localhost:8080.

## Notes

- This is an MVP and location data is built-in sample data.
- Replace the data source with a GeoJSON API or PostGIS service to use real GIS data.
- Configure a Cesium Ion token for more realistic terrain and 3D Tiles.
