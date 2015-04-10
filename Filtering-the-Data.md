If you are using a big dataset you can use our Filtering Mechanism.
In the first step of the flow - You can search for the Geographic place you want to check the data on, and then you can use our built in filters, such as: Circle, Rectangle and Polygon.

Filtering your data will do all the rest of the processing faster - Instead of running your algorithms on all of your dataset, do it only on a small part of it which you are interested about, Or you can skip this part and process the whole dataset.

The filtering occures in the Node.js app, in order to filter your data - you need to use our <a href="https://github.com/akrabi/GETIOM/wiki/Rest-API">REST API</a>, and pass the parameters of the shape you want to filter (in case that you want to add a new filter for example).

For example, a Rectangle filtering:
* **/filter/location/rectangle**

  **_Parameters_**: lat1,lng1,lat2,lng2 - which are the bounding edges of the rectangle.<br>
  **_Return_** : Return all entries for which their coordinates are inside the given rectangle.

You can read more about it in our <a href="https://github.com/akrabi/GETIOM/wiki/Rest-API">REST API</a> Wiki.
***

## Circle Example:
![Circle Example](https://github.com/akrabi/GETIOM/blob/master/Examples/Photos/circle_example.png)

***
## Rectangle Example:
![Rectangle Example](https://github.com/akrabi/GETIOM/blob/master/Examples/Photos/rectangle-example.png)

***
## Polygon Example:
![Polygon Example](https://github.com/akrabi/GETIOM/blob/master/Examples/Photos/polygon-example.png)