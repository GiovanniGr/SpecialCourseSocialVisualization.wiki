**The visualization website can be found [here](https://giovannigr.github.io/)**

# Report of the SpecialCourse in Social Visualization

In this report, I will go through each step I followed in this project. In particular, the project has been ideally organized in 5 sections: 
  1. Idealization
  2. Data Retrieving and Networks creation
  3. Statistics analysis
  4. Machine Learning classification
  5. Web visualization
  
As mentioned before, the different sections are only logically ordered, but they have to be considered circular steps in which for each, updates and changes have been made to all the other sections. 

##    1. Idealization

The idea of this project is to study several different characteristics for many-to-many asynchronous networks structures and to try to classify a given network, based on those statistics, into different categories. For this project I greatly followed the ideas in [this reference](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/Many_to_many_asynchronous_fundamental_structures.pdf).

The networks will be the discussions in [Reddit](https://www.reddit.com). Each discussion will create a comment network (i.e. the tree created by the comments in the discussion) and an author network (i.e. the graph created by the authors of the comments, linked if they replied to each other).

It has been chosen to focus on two categories (i.e. two subreddits). As a starting point, the two subreddits will be very different two enhance the inter-separation, and in this case, will be ["puppies"](https://www.reddit.com/r/puppies/) and ["PoliticalDiscussion"](https://www.reddit.com/r/PoliticalDiscussion/).

The statistics analyzed are focused on three macro-categories: the graph features derived by the author graph, the tree features from the comment trees and some time features from the life span of the discussion. Each feature will be analyzed more in detail. 

## 2. Data Retrieving and Networks creation

We chose to use Reddit because it has the best APIs for retrieving data and it is possible to fetch all the comments and the discussions with fewer restrictions with respect to other social networks. For this reason, a huge amount of data is available.

In this case, I tried two different approaches: fetch the data needed with the [APIs](https://www.reddit.com/dev/api/) by Reddit and retrieve the data needed from [historical databases](https://files.pushshift.io/reddit/).

In [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/retrieveData_createNetworks.ipynb), I show how to use the first method. This method has been reached after numerous attempts.

In [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/retrieve_from_archive.ipynb), [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/clean_comments_monthly_retrieved.ipynb) and [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/build_network_from_archive_retrieved.ipynb) , a second method is used to retrieve the data. In particular, the data is fetched from databases updated every month of all the submissions done on the subreddit. From those databases is possible then to retrieve the discussions and filter the wanted.

The networks are then created in [this final notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/enrichNetwork_createDictionary.ipynb) by linking the nodes (i.e. comments or authors) by the replies of each comment in the discussion. All these processes are described in the notebooks above and they will be explained in more detail in one section below.
 
This section took a lot of time to be completed. The first method allows for better control of the data fetched and finer customization. On the other hand, limits on the number and frequency of request actions make this system not scalable for a big amount of data. With the second method, all the submissions of a month are downloaded and it is possible then to filter only the subreddits of interest. In this way, there is a big waste of resources but the entire process is faster if there is the necessity of having data for several months and a big amount of submissions.

This section gave me the possibility to study and work with the APIs in general and for Reddit in particular. In addition, it allowed me to work with json files and the networkx library.

## 3. Statistics analysis

In this section, we enter the hot part of the project. While creating the networks, a number of features have been computed and stored. In particular, for each submission, three categories of features have been collected:

1. Author specific stats:
  * number users
  * number edges
  * dimension largest connected component
  * reciprocity value
  * diameter
  * cluster coefficient
    
    
2. Comments specific stats:
  * number comments
  * number direct comments
  * max depth
  * H-index
  

3. Lifetime related stats:
  * lifetime
  * average time
  * median time
  * lifetime 95 percentile
  
[This notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/visualise_statistics.ipynb) plots the histograms for each feature.

Many different steps contributed to the final result. In particular, many efforts have been focused on the choice of the submissions to filter out. If initially, the idea was to take all the submissions, independently of the number of comments, we progressively gave more importance to this factor, and eventually, we greatly relied on it.

In particular, the procedure followed is the one described [here](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/e2100786118.full.pdf) (where "cascade" is our submissions, "false-news" and "true-news" are the two categories "puppies" and "PoliticalDiscussion" and "size" is the number of comments) *"To create a size-matched corpus of cascades, we consider each true-news cascade and randomly sample a matching cascade of false news, uniformly at random with replacement, from the set of false-news cascades of the same size. If no false- news cascade of the same size exists (an occurrence affecting only a relatively small fraction of cascades in both datasets, but not necessarily in a more general setting), the true cascade is not included in the subsampled cascade corpus. We refer to this process as matching false cascades to true cascades. The result is two subsampled cascade corpuses with the exact same distribution of sizes; the included cascade sizes are a subset of the cascade sizes in the original datasets.*"

A detailed representation of all the features can be found in [this notebook]. Below, the most interesting features are shown. The choice of "the most interesting" will be clearer in the Machine Learning section.


<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/temporal.png" alt="Material Bread logo" align="center">
</p>
<p align="center">
Fig. 1: Temporal histogram of the number of comments during the time for the subreddits
</p>

In Fig. 1, it can be seen the distribution of the comments written in 2 years for "puppies" and "PoliticalDiscussion" subreddits. The histograms show that the number of comments for PoliticalDiscussion is higher than for puppies. Moreover, while the distribution for puppies is constant over time, for PoliticalDiscussion it presents clearly some peaks. These correspond to some popular political events. For example, the highest peak corresponds to November 2021 (as the starting point is the 1st. June 2019 and the peak is after 16-17 months), hence when the presidential elections took place in the USA. This is also intuitive as usually people are more active and engaged towards big events. As the number of comments for "PoliticalDiscussion" was an order of magnitude greater than for the other subreddit, I decided to take "puppies" as a reference in the distribution and to map each submission as described before.

The image below shows what just described.
<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/num_comments.png" alt="Material Bro" align="center">
</p>
<p align="center">
Fig. 2: Distribution of the number of comments for each subreddit  
</p>

The histograms above are identical, as expected. In fact, a match has been performed to filter out from "PoliticalDiscussion" the submissions for which no "puppies" submissions were matching. In this way, all the biases derived from the difference in dimensions are filtered out. In fact, in a previous version of the project in which all submissions were left, the machine learning algorithm was classified based on the size of the submission, as the number of comments for "PoliticalDiscussion" was orders of magnitude, on average, bigger than for "puppies". 
In general, it can be seen that the histograms have an exponential decrease with respect to the number of comments (N.B. The scale on the y-axis is exponential). This means that in the great majority of the cases, a submission has few comments. Nevertheless, there are few cases in which there is a considerably higher number of comments (over 50). 


### Lifetime features

Having equalized the size of the submissions, the next step is to analyze some of the features listed above. For reasons of slenderness and readability, only a few features have been visualized here, but in [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/visualise_statistics.ipynb) all of them are shown.

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/lifetime.png" alt="Materia" align="center">
</p>
<p align="center">
Fig. 3: Distribution of the 95 percentile of the lifetime for each subreddit  
</p>

In Fig. 3, the 95% lifetime is shown. This is the 95-percentile of the time passed from the last comment of submission and its first one. It can be seen that even though in both cases the maximum is similar (about 4 months), there are many more examples for "puppies" in which the lifetime is longer, especially after 30 days. In my opinion, this is due to the speed of political news and actuality. If posts related to puppies are extemporaneous and not related to any actual event, differently is for political posts. These are usually related to some event in real life and they are of interest only in a short span, as the attention period of the public opinion is becoming shorter and shorter. On the other hand, a post of a puppy grabs attention more independently, but then other factors, such as the preference by the social of showing before more recent posts (N.B. that for "PoliticalDiscussions" the submission rate was orders of magnitude higher) play an important role in the lifetime.


### Comment network

After seeing a general feature of the submissions (lifetime), it's time to start looking at the networks built over them. In this project, two networks have been built starting from each post: a comments network and an author network. The author's network will be explained later on. The comments network is indeed a tree in which the root is the first comment of the discussion, each node is a comment and a node is a child of another comment if it is its direct reply.  An example can be seen below. (N.B. that the first comment visible on the left image is the third node in the first line, "t1_gfmsxdk")

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/commentsTree.png" alt="Matdfgesdsggssdfsria" align="center">
</p>
<p align="center">
Fig. 4: Parallelism between one submission and its comment tree.  
</p>

Having a comment tree for each submission allows studying several different properties. On the image below, the number of direct comments (i.e. the number of replies to the first post, e.g. 7 in the example above) and the maximum degree of depth (i.e. the maximum number of replies to replies, e.g. 5 in the example above) are shown.

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/direct_depth.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 5: Distribution of the number of direct comments and the maximum depth for each subreddit.  
</p>
  
It can be seen from the histograms above that these features decrease exponentially with the growth of the different amounts. So there are many more submissions with a little number of direct comments than with a big number, for example. This is also affected by the fact that the number of total comments is exponentially decreasing, as seen before. Regarding the different subreddits, it can be seen that "puppies" have many more direct comments than "PoliticalDiscussion". This means that generally, people tend to not have a proper conversation in a puppy post, but just to comment on the initial comment (usually an image). On the other hand, in a political context, people tend to create more discussions, in which a user replies to a reply of another user and so on. In this way, the number of direct comments is lower.
For the same reason, on the opposite, the maximum depth decreases slower for "PoliticalDiscussion" and there are many more cases in which the amount is higher.

Below, an example of this behaviour:

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/commentsExample.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 6: Difference between a typical "puppies" (on the left) and "PoliticalDiscussion" (right) comment tree.  
</p>


### Author network

The second type of network built over submission is the author network. In this graph, every node represents a user that wrote a comment in the submission and there is a direct link between user1 and user2 if user2 replies to a comment of the user1.
Below an example:

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/authorGraph.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 7: Parallelism between one submission and its author graph.  
</p>

As before, we can study different features from this set of networks. Again, the detailed representation of all the histograms is shown in [this notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/visualise_statistics.ipynb), and below we show just a couple of them. In particular, we will see the histograms for the size of the largest connected component and the diameter of the graph.

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/conn_diam.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 8: Distribution of the size of the largest connected component and the diameter for each subreddit.
</p>

In the image above, the distribution of the two features for the two subreddits is shown.
First of all, it is worth specifying that all the authors reply to another comment (at least as a reply to the first one), so the author's graph is always all connected. In this case, the largest connected component is computed by the undirect version of the graph, removing the author that started the submission. The diameter is the longest minimum distance between any pair of vertices.

It can be seen that as always the features decrease exponentially for the same reasons as before.

We can see that for "PoliticalDiscussion" both features tend to have higher values and more examples in the higher values than not for "puppies". This is because, typically, in a political discussion the users (as seen before with the comments features) tend to reply to each other and to create a proper conversation. In this way, each user participates in the main discussion and therefore the connected components are bigger. On the other hand, in a "puppies" discussion, the users tend to reply to the first comment (as seen before with the direct comments) or to reply in a muddler way, so removing the first author, the components tend to be unique or few users. 

For the diameter, the explanation is analogous. Having main conversations in "PoliticalDiscussion", the distances between authors of different conversations are bigger. On the other hand, in the "puppies" subreddit, users reply more frequently to the first author and the distance between two of them is often the author itself or a few steps more.

Below, a real example:

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/authorExample.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 9: Difference between a typical "puppies" (left image) and "PoliticalDiscussion" (right) author graph.  
</p>

## 4. Machine Learning classification

For the classification of the submissions in the two subreddits, we chose to work with a random forest classification algorithm. This is because of their ease of use and relatively few parameters to tune. As always, in the [notebook](https://github.com/GiovanniGr/SpecialCourseSocialVisualization/blob/main/notebooks/MachineLearning.ipynb) for this part everything is shown in more detail and the entire process is visible. In this section, I'm going to show only a few results of a small part of the analysis. 

In particular, in this section, I show the results by filtering only the submissions with the same number of comments (as done before) and with a number of comments between 10 and 29. Moreover, I show only the results with all the features taken into consideration.

<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/Screenshot%202022-01-20%20at%2018.11.52.png" alt="Matdfgeria" align="center">
</p>
<p align="center">
Fig. 10: Importance of each feature for the classification.
</p>

As it can be seen from the label above the graph, with this easy machine learning technic we reached a decent accuracy of almost 90%.
The most important features that the model takes into account are the size of the largest connected component and the diameter. The median time has also strong importance. "Number of direct comments" is the first feature per importance related to the comments graph.
It is strange to see that the random forest gives more importance to the number of comments than for cluster coefficient or H_index, as the number of comments is the same in the two groups.

The importance of the features has been discussed in the sections before and this scale was expected by the considerations done. It is still interesting to see the relative importance between the sets of features. For example, the graph shows that the most important features are the ones related to the author's graphs.

## 5. Web visualization

To conclude this project, a website has been designed and implemented. The goal is to create interactive visualizations of the different features and to show examples of them through the submissions. I recommend visiting it from a laptop (not a phone) for dimensioning reasons. Lastly, for a better user experience, it is better to have the latest version of the browser as certain functionalities are supported only in the newest (e.g. the smooth scrolling).

The website can be found [here](https://giovannigr.github.io/)