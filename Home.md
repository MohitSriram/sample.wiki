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

b) GraphX is used for graph data. In this question we have created a graph consisting of vertices and edges then we are applying page rank algorithm which is used to find the most referenced value.

### 1.Explain the idea of your work done for this Exam briefly.
* First we  build.sbt with the following libraries dependencies and download the dependencies. The main libraries are spark-graphx and graph frames for this question.
* in the next step is to set spark configuration and set a spark session
* The group-edges.csv is used as dataset to create a data frame df_edges
* A data frame named dfedges is created using the dataset group-edges.csv
* A data frame named dfgroups is created using the data set meta-groups.csv
* Next we created a temp view used it to create edges and vertices and using that we are printing vertices and edges. Using count method we are printing total number of vertices and edges.



### 2.Explain the usage of the above all questions in today’s World.
Task 1 we locate the normal companions which is a need in this day and age of web-based social networking. 
For instance consider utilizing Facebook without the alternative of shared companions we may not be companions with individual who is our's companion. We may overlook the solicitation since we don't have the alternative to know the individual with basic companions which makes us to be with insignificant companions.
Task 2 we use Spark Data Frames, rdd's, SparkSQL and apply various questions on information also, get the outcomes. Assume an individual is working for an organization and that individual need to know the insights regarding specific client or need a few clients who meets certain models the worker can bring those outcomes utilizing these sort of inquiries without upsetting the genuine information.
Task 3 we use Spark Streaming which process the continuous information of association for model twitter information can be utilized to stream and perform different activities, for example, word check what's more, a lot more which thus can assist associations with making choices.
Task 4 We use graphX and diagram outlines we likewise page rank calculation which is utilized by google web index. In the event that we search something in google it use page rank calculation and presentations



### 3.Mention the portion of the project clearly which you have worked.
* First we  build.sbt with the following libraries dependencies and download the dependencies. The main libraries are spark-graphx and graph frames for this question.
* in the next step is to set spark configuration and set a spark session
* The group-edges.csv is used as dataset to create a data frame df_edges
* A data frame named dfedges is created using the dataset group-edges.csv
* A data frame named dfgroups is created using the data set meta-groups.csv
* Next we created a temp view used it to create edges and vertices and using that we are printing vertices and edges. Using count method we are printing total number of vertices and edges.




## 4.What challenges you faced during the development process.
I have not faced anything in particular which this task. i have some minor issues but  my teammates helped me with those. My main issue was Built. First updated with 2.13 version which the project didn't build good.


## 5.Explain the milestones of your project

We are friends we have divided the work equally and first worked on our tasks
which we planned at the first and my task was Task-4  and helped each other if find they  find any difficulties. So totally collaborated and successfully completed our lab.



 


