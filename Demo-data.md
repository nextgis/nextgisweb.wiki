Datasets and services for testing NGW capabilities

* Geographic area: Krymsk
* [Download](https://www.dropbox.com/sh/8op44j87qx00nd1/AAA-TJkxC9khll1qVG5vvStna?dl=0)

Vector layer 1
--------------

* description: Buildings 
* filename: buildings.geojson
* format: GeoJSON 
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

MapServer style
---------------

* description: TXT file with style description.
* filename: buildings-mapserver.style

Vector layer 2
--------------

* description: Road network 
* filename: highways.shp 
* format: ESRI Shape
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

QGIS style
----------------------

* description: QML file with style description.
* filename: highways.qml

Vector layer 3
--------------

* description: City boundary
* filename: krymsk.geojson
* format: GeoJSON
* source: OpenStreetMap
* instruction: Add vector layer

Satellite image
------------------

* description: DigitalGlobe 0.5 m resolution satellite image
* filename: panchrome.tif
* format: GeoTIFF
* instruction: create raster layer, create raster style, add to the map

External WMS service 1
----------------------

* description: address plan
* wms link: http://gis-lab.info/cgi-bin/wmskrymsk?
* instruction: create WMS connection, create WMS layer from this connection, select annotation and polyline as layers, select png, add WMS layer to the map

External WMS service 2
----------------------

* description: Public Cadaster Map of Russia
* wms link: http://maps.rosreestr.ru/arcgis/services/Cadastre/CadastreWMS/MapServer/WMSServer?
* instruction: create WMS connection, create WMS layer from this connection, select all layers as layers, select png, add WMS layer to the map

External database
-----------------
* description: Topographic nomenklature - sheets
* database link: gis-lab.info
* database name: gen
* credentials: guest/guest
* layer: topo500m-rus
* ID: gid, geom_field: geom
* instruction: create PostGIS connection, create PostGIS layer using this connection, create MapServer style, add style layer to the map
