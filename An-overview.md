This is a tl;dr of the entire project, or, at least, it tries to be such. This is suggested for people who already knows something about OpenStreetMap GIS tools used in real life maps.

## The exporter
Game data exporter is written in C# and it generates [OpenStreetMap data](https://wiki.openstreetmap.org/wiki/Elements) for both visual map and routing map, along with a SQLite database with countries, cities, services, companies... and a folder with their assets.

## The backend
The main backend is based on Django which exposes numerous APIs for exposing map data to the FE. Visual map is handled by PostGIS, a GIS extension for PostgreSQL, which is queried by Django. Routing map is handle by [OSRM](http://project-osrm.org/), where Django acts essentially like a proxy.
Also SQLite database is "exposed" to the FE, in combination with another PostgreSQL database which is used mainly for Django stuff and events data.

## The frontend
Written in Angular, which is the worst framework for this type of application, in fact it needs to be rewritten ASAP to a more performant one like React or Vue. The core is made by [mapbox-gl-js](https://github.com/mapbox/mapbox-gl-js) which from v2.0.0 requires an API key, and for this reason it's left to v1.x.x. The best thing is to switch to [maplibre-gl-js](https://github.com/maplibre/maplibre-gl-js) which is a fork of mapbox-gl-js supported by OSM community. If you want to contribute, you know what to do. Anyway mapbox-gl-js calls Django's APIs which returns OSM-like data for both roads and POIs. Players are imported in map as GEOjson data, with live data coming from a websocket (in VTLOG case). The rest of data is pulled whenever requested from Django's APIs.

***

### What if want to help you?
Please check the issues in repositories.
