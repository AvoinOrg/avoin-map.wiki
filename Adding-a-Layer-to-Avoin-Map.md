Writer: tomtom7979 (developer) (Version. 0.1)

[Avoin Git](https://github.com/AvoinOrg/)\
OpenOrg's work instructions have been compiled into this document. These instructions are made from a QGIS, PostgreSQL and GeoServer perspective. These instructions can be used, for example, in Next.js map applications.

# QGIS
QGIS is a free and open source cross-platform desktop Geographic Information System application. QGIS supports viewing, editing, importing, exporting, printing and analyzing spatial data.
* Select a layer from the list and click the right mouse button.
* Select Export --> save Features As ... 
> <img width="361" alt="image" src="https://user-images.githubusercontent.com/22858129/222358662-369e6e20-eb22-4745-aa62-1757600116b6.png">
* You can export the data to many different file formats. 
* The most used are ESRI Shapefile, GeoJson - Newline Delimited, PostgreSQL SQL Dump.
> <img width="151" alt="image" src="https://user-images.githubusercontent.com/22858129/222359306-a44a2631-067d-43f8-96f8-bb262c805ea1.png"> 
* Save Vector Layer as...
> <img width="1405" alt="image" src="https://user-images.githubusercontent.com/22858129/222367012-6a5cb557-dbbf-4c34-a428-7e7c2630baaa.png">

# PostgreSQL (ex. pgAdmin 4)
Postgres is a  open-source relational database management system emphasizing extensibility and SQL compliance.
* e.g. import the file Postgresql: \i 'path/to/file.sql'
* If you need to change the coordinates to geometry, you can use the following syntax:\
SELECT ST_GeometryN(geometry, 1) FROM helsinki_buildings;
* [Ogr2ogr](https://gdal.org/programs/ogr2ogr.html) converts simple properties between file formats and is able to import data to a database:\
ogr2ogr -f "PostgreSQL" PG:"host=gis.avoin.org port=15432 user=user dbname=test password=password" Helsinki_buildings.json -nln Helsinki_buildings
> <img width="990" alt="image" src="https://user-images.githubusercontent.com/22858129/222368376-a64ad835-1f85-423b-ac37-5f61ad8a1580.png">
> <img width="385" alt="image" src="https://user-images.githubusercontent.com/22858129/222368806-fe44449f-8ff4-4dc5-ad6e-0bd5f524b4d9.png">

# GeoServer
GeoServer is an open-source server written in Java that allows users to share, process and edit geospatial data. 
> [AvoinGeoServer](https://gis.avoin.org/geoserver/)
> <img width="163" alt="image" src="https://user-images.githubusercontent.com/22858129/222379839-13376af5-6c3c-4b09-8359-2f10f67c6b4a.png">
> <img width="310" alt="image" src="https://user-images.githubusercontent.com/22858129/222379908-bf3487b7-ac2b-4c6f-8a6c-6159656f5203.png">
## Add new data source 
If a new database, then create a new store.
> <img width="91" alt="image" src="https://user-images.githubusercontent.com/22858129/222379980-a6176353-58a1-4e7d-baec-2597e1c414bb.png">
> <img width="719" alt="image" src="https://user-images.githubusercontent.com/22858129/222386208-3cf8d61d-9cfc-4b44-9638-6e94580bab71.png">
## Add new Layer  
A new Layer must be assigned to GeoServer from each database table.
> <img width="207" alt="image" src="https://user-images.githubusercontent.com/22858129/222380025-93a29208-8a91-462c-9fd9-9ddc7b0d96b1.png">
Calculate the coordinates:
> <img width="334" alt="image" src="https://user-images.githubusercontent.com/22858129/222384289-93585048-0a92-4703-89dd-a07d8a7d5d2b.png">
You can customize the features, the geometry should be set as follows::
> <img width="1314" alt="image" src="https://user-images.githubusercontent.com/22858129/222384793-437a055f-7e5e-4075-9c51-20ee8ed50449.png">
Select the correct file image formats and set the correct zoom levels:
> <img width="162" alt="image" src="https://user-images.githubusercontent.com/22858129/222380456-2b6d04ad-b812-4648-a01d-73a29052bdf6.png">
> <img width="1328" alt="image" src="https://user-images.githubusercontent.com/22858129/222385264-26b3f7eb-8421-42c2-89e6-fb612eb981e5.png">
> <img width="48" alt="image" src="https://user-images.githubusercontent.com/22858129/222380493-5d170ccf-9925-4353-a71f-2a9b8172159c.png">
Save and you have a new tilemap in use:
https://gis.avoin.org/geoserver/gwc/service/tms/1.0.0
> <img width="1078" alt="image" src="https://user-images.githubusercontent.com/22858129/222380562-f4cb3cb6-9d98-48cb-baca-7e3fff584610.png">

# Next.js
Next.js is an open-source web development framework created by Vercel enabling React-based web applications with server-side rendering and generating static websites. 
In the Next application, you can use a new layer by editing the [layerConf.ts](https://github.com/AvoinOrg/climate-map/blob/ol/src/app/app/fi-forest/layers/finlandForests/layerConf.ts) -file.
> <img width="611" alt="image" src="https://user-images.githubusercontent.com/22858129/222381142-30ee9d76-12e9-4216-98f2-ea8dd0b396cd.png">



















