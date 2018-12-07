### Example ArcGIS REST Service Data

http://www.arcgis.com/home/item.html?id=8176fb83e8ff4249a16c97f8b1da1151#overview

http://services5.arcgis.com/GfwWNkhOj9bNBqoJ/arcgis/rest/services/nynta/FeatureServer/0

```bash
$ wget 'https://services5.arcgis.com/GfwWNkhOj9bNBqoJ/arcgis/rest/services/nynta/FeatureServer/0/query?f=json&where=1%3D1&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outSR=4326&outFields=BoroCode,BoroName,NTACode,NTAName' -O examples/data/nyc-neighborhoods.json
```