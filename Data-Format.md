**# Data Format**

The information we work with is formatted as GeoJSON. More precisely, each GeoJSON object should be of type "Feature" and should have a "geometry" member of type "Point" in a geographic coordinate reference system. All additional information should be under "properties" member.

Example (A twitter message):

`{`
  `"type": "Feature",`
  `"id": "TwitterMessage",`
  `"geometry": {`
          `"type": "Point",`
          `"coordinates": [102.0, 0.6]`
  `},`
  `"properties": {`
    `"msg": "Hello World!",`
    `"time": "259797929",`
    `"client":"twitter_instagram"`
  `}`
`}`