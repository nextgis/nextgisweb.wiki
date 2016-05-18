Datasets and services for testing NGW capabilities

* Geographic area: Krymsk

Vector layer 1
--------------

* description: Buildings 
* filename: buildings.shp 
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

MapServer style
---------------

* description: TXT file with style description.
* filename: buildings-mapserver.txt

Vector layer 2
--------------

* description: Road network 
* filename: highways.shp 
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

QGIS style
----------------------

* description: QML file with style description.
* filename: highways.txt

Satellite image
------------------

* description: DigitalGlobe 0.5 m resolution satellite image
* filename: panchrome-rgb.tif
* instruction: create raster layer, create raster style, add to the map

External WMS service 1
----------------------

* description: address plan
* wms link: http://gis-lab.info/cgi-bin/wmskrymsk?
* instruction: create WMS connection, create WMS layer from this connection, select annotation and polyline as layers, select png, add WMS layer to the map

External WMS service 2
----------------------

* description: 
* wms link: http://maps.rosreestr.ru/arcgis/services/Cadastre/CadastreWMS/MapServer/WMSServer?
* instruction: create WMS connection, create WMS layer from this connection, select all layers as layers, select png, add WMS layer to the map

External database
-----------------

POIs