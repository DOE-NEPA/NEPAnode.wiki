This addition was implemented ~3/20 and has been successfully installed alongside Geonode on the soon to be production NEPAnode2 Test site (link above).

### [Project Fork of Django-Leaflet-Storage](https://github.com/JJediny/django-leaflet-storage)
### [Project Fork of Leaflet-Storage](https://github.com/JJediny/Leaflet.Storage)

## Install django-leaflet-storage and leaflet-storage map client (on github)
Completed 3/23/15 - Need to transfer notes into docs
Example - http://54.197.226.56/geojson/map/new

Basic shorthand steps: 
git clone for django-leaflet-storage in nepanode project (/nepanode/nepanode/django-leaflet-storage) using python setup.py install
-> syncdb/collectstatic 
-> cd into new dir 
-> git clone for leaflet-storage
-> install nodejs and npm 
-> npm install grunt 
-> grunt 
-> npm install -g bower 
-> bower install .
-> simlink leaflet-storage Static/JS/CSS/Templates into nepanode's static dir under `storage` 
-> collectstatic 
-> service apache2 restart

Only two issues w installing ontop of Geonode: 

1. Setup cause no conflicts or adverse affects to geonode; major concern as this application requires all databases to be geoenabled (i.e. both use `django.contrib.gis.db.backends.postgis` in local_settings and DB needs to be manually changed to add the PostGIS extensions to standard postgresql used for geonode's non-geo tables).
2. uMAP the name project based on the app is both a django project and django app... the base.html uMAP uses contains code/ref needed for the application to run. Contacted repo owner/creator who helped me find what I needed... merge code/template tags FROM https://bitbucket.org/yohanboniface/umap/src/cea194edb8d4112e30206d1b763a6250c43b0f1e/umap/templates/base.html?at=master TO https://github.com/JJediny/django-leaflet-storage/blob/master/leaflet_storage/templates/leaflet_storage/map_detail.html make sure you DO NOT include extends site_base.html. 
 

### Current Status
* Users are synonymous in geonode/leaflet-storage
* Create New GeoJSON layer w dynamic attributes 
* Users can upload GeoJSON/CSV/KML/GeoRSS/GPX/OSM
* Users can choose from 10 basemaps or add their own custom tile service OR use the custom tile service as a way to trace maps from our mapwarper site
* Layers can be created with Remote/Dynamic data services (supports GeoJSON/CSV/GeoRSS); one test map is using a geojson WFS request to geonode's geoserver with a CQL filter applied realtime everytime the map is viewed in the client.
Map Annotation/presentation with attribute injection into a MarkDown template (i.e. media/href/iframes) w both Panel or Popup display supported

### To Do
* Leverage django-leaflet-storage's pre-configured social authentication (python-social-auth) to allow social auth for entire geonode.
* Add WMS preview table with user provided URL to register available layers from nepanode via response GetCapabilities.
* Based on WMS layers create a templated/construct URL that will

![Django-Leaflet-Storage and Leaflet-Storage Map Client](http://i.imgur.com/a0mSrJv.jpg)