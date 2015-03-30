In order to use GETIOM, an API which allows GET requests to the database containing the GeoTagged information and returning it in the specified GeoJSON format. The API has a REST like url structure but requires only GET requests to be implemented. Therefore, from now on all paths refer specifically to GET requests to those paths.

**/dbsize**

Parameters: None Return : The number of entries in the database

**/filter**

Parameters: None Return : Return all entries in the database

**/filter/location/circle**

Parameters: Return : Return all entries for which their coordinates are inside the given circle.

**/filter/location/rectangle**

Parameters: Return : Return all entries for which their coordinates are inside the given rectangle.

**/filter/location/polygon**

Parameters: Return : Return all entries for which their coordinates are inside the given polygon.