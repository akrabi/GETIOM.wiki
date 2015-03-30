
The information we work with is formatted as <a href="http://geojson.org/">GeoJSON</a>. More precisely, each GeoJSON object should be of type **"Feature"** and should have a **"geometry"** member of type **"Point"** in a geographic coordinate reference system. All additional information should be under **"properties"** member.

GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon. Lists of geometries are represented by a GeometryCollection. Geometries with additional properties are Feature objects. And lists of features are represented by a FeatureCollection.
You can read more about it in the <a href="http://geojson.org/geojson-spec.html">The GeoJSON Format Specification</a>

Example (A single Twitter message):

```
{
  "type": "Feature",
  "id": "TwitterMessage",
  "geometry": {
          "type": "Point",
          "coordinates": [102.0, 0.6]
  },
  "properties": {
    "msg": "Hello World!",
    "time": "259797929",
    "client":"twitter_instagram"
  }
}
```

And an example of a collection of messages:
```
{
"type": "FeatureCollection",
 "features": [ 
   {
     "type": "Feature",
     "id": "TwitterMessage",
     "geometry": {
          "type": "Point",
          "coordinates": [102.0, 0.6]
      },
       "properties": {
       "msg": "Hello World!",
       "time": "259797929",
       "client":"twitter_instagram"
     }
   }
 ]
}
```
