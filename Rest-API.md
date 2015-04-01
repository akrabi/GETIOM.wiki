In order to use <a href="https://github.com/akrabi/GETIOM">GETIOM</a>, an <a href="http://en.wikipedia.org/wiki/Web_API">API</a> which allows <a href="http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods">GET</a> requests to the database containing the GeoTagged information and returning it in the specified <a href="http://geojson.org/">GeoJSON</a> format is required. The API has a <a href="http://en.wikipedia.org/wiki/Representational_state_transfer">REST</a> - like url structure but requires only <a href="http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods">GET</a> requests to be implemented. Therefore, from now on all paths refer specifically to <a href="http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods">GET</a> requests to those paths.

In order to add your server to the project, go to the app.js file (located under `/backend/`) and modify the next line:

`var restURL = "http://localhost:8081/messages"`

You can use our server example inside: `/RestExamples/NodeRestServices`. <br>
We have there a working <a href="https://nodejs.org/">Node.JS</a> server with a fully working REST server - inside it you can load your own `.JSON` <a href="http://geojson.org/">GeoJSON</a> file and use it on your own data! <br>
In order to use it just type: <br>
`node server.js` <br>
The server will load the GeoJSON file specified in this line: <br>
`var messages = JSON.parse(fs.readFileSync('./models/messages.json', 'utf8'));` <br>
The default server's settings are: `localhost:8081` (can also be modified manually).
***

###  REST API

* **/dbsize**

 **_Parameters_**: None.<br>
 **_Return_**: The number of entries in the database.

***

* **/filter**

  **_Parameters_**: None.<br>
  **_Return_**: Return all entries in the database.

***

* **/filter/location/circle** 

  **_Parameters_**: lat,lng,radius. <br> 
  **_Return_** : Return all entries for which their coordinates are inside the given circle.

***

* **/filter/location/rectangle**

  **_Parameters_**: lat1,lng1,lat2,lng2 - which are the bounding edges of the rectangle.<br>
  **_Return_** : Return all entries for which their coordinates are inside the given rectangle.

***

* **/filter/location/polygon**

  **_Parameters_**: TO BE IMPLEMENTED.<br>
  **_Return_** : Return all entries for which their coordinates are inside the given polygon.

***