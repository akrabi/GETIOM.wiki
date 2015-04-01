Currently <a href="https://github.com/akrabi/GETIOM">GETIOM</a> is supporting 3 clustering algorithms:
* <a href="http://en.wikipedia.org/wiki/Hierarchical_clustering">Hierarchical Clustering</a>
* <a href="http://en.wikipedia.org/wiki/K-means_clustering">K-means Clustering</a>
* Grid Clustering (Not yet fully implemented)

In order to run and use these algorithms - You can choose each one in the clustering menu during the flow.

Manually adding clustering will be added later to the project.

***
### Hierarchical Clustering

We use <a href="https://github.com/harthur/clusterfck">Clusterfck</a>, which is a JS cluster analysis open-source library.
`hcluster` returns an object that represents the hierarchy of the clusters with left and right subtrees. The leaf clusters have a value property which is the vector from the data set.
You can specify the distance metric, one of `euclidean` (default), `manhattan`, and `max`. The linkage criterion is the third argument, one of `average` (default), `single`, and `complete`.
For more information about the Hierarchical Clustering - please check their <a href="https://github.com/harthur/clusterfck">Github</a> project.

***
### K-Means Clustering

For K-Means, We also use <a href="https://github.com/harthur/clusterfck">Clusterfck</a>.
Our project flow's let's you choose the K variable very easily in the clustering level.
For more information about the K-Means Clustering - please check their <a href="https://github.com/harthur/clusterfck">Github</a> project.