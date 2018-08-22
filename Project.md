This is the final project for this machine learning course and it will test some medium to high level machine learning algorithm knowledge. US crime arrest data set will be used for this final project.  The steps for this project is as follows:

**Part A**:

1.	Download the data set from the link https://www.kaggle.com/deepakg/usarrests. It can also be downloaded form https://vincentarelbundock.github.io/Rdatasets/datasets.html (search for USArrests). 

2.	Clean the data for importing into a suitable tool and to use for analysis. All missing values should be either estimated or removed for the cleaning purpose.

     [If you are using R, _na.omit_ function will be helpful]

3.	Standardize the data set so that they have zero mean value and standard deviation of one.

     [If you are using R, _scale_ function will be helpful]

4.	Use an appropriate algorithm to group the observations of the data sets by measuring the distances. Use either Euclidean distance (https://en.wikipedia.org/wiki/Euclidean_distance). 

     (N.B – Bonus mark for calculating dissimilarity measures. You can use Pearson correlation distance, Spearman correlation distance or Kendall correlation distance).

      [If you are using R, _get_dist_ and _fviz_dist_ function will be helpful]

**Part B**: 

Use the K-means clustering concept for the following part. Use extensively the appropriate tool (R or RapidMiner or Weka) based on your convenience for this section.
1.	Use the K-means clustering algorithm for the USArrest data set by the following steps: 

    [If you are using R, _kmeans_, _centers_, _nstart_ and _fviz_cluster_ functions will be helpful]

    a.	Assign the number of clusters (K) that is to be created

    b.	Choose randomly k objects from the above data set as the initial cluster means or centres.

    c.	Allot each of the observation to their closest centroid. Use the Euclidean distance between the object and the centroid for this purpose

    d.	For each of the k clusters that is allotted previously, update the centroid of the cluster by computing the new mean values in the cluster.

    e.	Iterate steps c and d until the cluster assignments stop changing or the maximum number of iterations is reached.
 
2.	Determine the most optimal number of clusters for the above dataset by the elbow method of clustering. Use the following steps for the same: (For more information, go to https://en.wikipedia.org/wiki/Elbow_method_(clustering) ). 

    [If you are using R, _fviz_nbclust_ function will be helpful]

    a.	Fine the K-means of clustering algorithm for different values of k. Use at least 5 K values. 

    b.	For each of the k, find the total WSS (Within-cluster sum of square) (For more information about WSS, go to https://en.wikipedia.org/wiki/K-means_clustering)

    c.	Plot the WSS curve according to the different number of clusters k.

    d.	Find the knee or bend location of the curve. 


