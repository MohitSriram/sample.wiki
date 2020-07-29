# Introduction:
This wiki page consists of Task 4 of exam 2. 

# Tools used:

Intellij.

# Question:

a.Perform Page Rank

b.State importance of using graphx on the chosen dataset.

# Dataset:

[https://www.kaggle.com/stkbailey/nashville-meetup](https://www.kaggle.com/stkbailey/nashville-meetup)

# Approach:

Update build.sbt with the following libraries dependencies and download the dependencies. The main libraries are spark-graphx and graph frames for this question.

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(409).png)

Create a scala file and import the libraries:

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(410).png)

Next step is to set spark configuration and set a spark session

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(412).png)

The group-edges.csv is used as dataset to create a data frame df_edges

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(413).png)

A data frame named df_edges is created using the dataset group-edges.csv

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(414).png)

A data named meta-groups.csv is used to create a data frame df_groups

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(417).png)

A data frame named df_groups is created using the data set meta-groups.csv

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(418).png)

printSchema() method is used to to print the schemas.

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(419).png)

Schemas of df_edges and df_groups:

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(421).png)

Next we created a tempview used it to create edges and vertices and using that we are printing vertices and edges. Using count method we are printing total number of vertices and edges.

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(425).png)

We used graph.vertices.show() method which gives the output as follows:

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(426).png)

We used graph.edges.show() and count method to count the number of edges and vertices which gives the output as follows:

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(428).png)

Page rank algorithm works on based on the references. The google page rank algorithm work as follows the item we search for will be displayed in order of references used by other web sites. Pagerank algorithm is applied in below code snippets:

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(429).png) 

Output of the page rank algorithm is 

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(430).png)

![](https://github.com/MohitSriram/sample/blob/master/Documentation/Screenshot%20(431).png)

b)

GraphX is used for graph data. In this question we have created a graph consisting of vertices and edges then we are applying page rank algorithm which is used to find the most referenced value.






 


