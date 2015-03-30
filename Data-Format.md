
The information our framework works with is formatted as <a href="http://geojson.org/">GeoJSON</a>. More precisely, each GeoJSON object should be of type **"Feature"** and should have a **"geometry"** member of type **"Point"** in a geographic coordinate reference system. All additional information should be under **"properties"** member.

GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon. Lists of geometries are represented by a GeometryCollection. Geometries with additional properties are Feature objects. And lists of features are represented by a FeatureCollection.
You can read more about it in the <a href="http://geojson.org/geojson-spec.html">The GeoJSON Format Specification</a>

Example (A single Twitter message):

```
{
  "type": "Feature",
  "id": "TwitterMessage",
  "geometry": {
          "type": "Point",
          "coordinates": [40.74763055, -73.99610782]
  },
  "properties": {
    "msg": "Hello World!",
    "time": "259797929",
    "client":"twitter_instagram"
  }
}
```

And an collection of messages example:
```
{
"type": "FeatureCollection",
 "features": 
[ 
   {
     "type": "Feature",
     "id": "TwitterMessage1",
     "geometry": {
          "type": "Point",
          "coordinates": [40.74763055, -73.99610782]
      },
       "properties": {
       "msg": "Hello Twitter World!",
       "time": "259797929",
       "client":"twitter_app_for_iOS"
     }
   },
  {
     "type": "Feature",
     "id": "FacebookMessage",
     "geometry": {
          "type": "Point",
          "coordinates": [33.75721055, -80.98310782]
      },
       "properties": {
       "msg": "Hello Facebook World!",
       "time": "259797929",
       "client":"facebook_android_client"
     }
   }
 ]
}
```
