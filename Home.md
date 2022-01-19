Welcome to the SpecialCourseSocialVisualization wiki!

# Report for Reddit ...

In this report, I will go thruogh each step I followed in this project. In particular, the project has been ideally organized in 5 sections: 
  1. Idealization
  2. Data Retrieving and Networks creation
  3. Statistics analysis
  4. Machine Learning classification
  5. Web visualization
  
As mentioned before, the different sections are only logically ordered, but they have to be considered circular steps in which for each, updates and changes have been made to all the other sections. 

###    1. Idealization

The idea of this project is to study a number of different characteristics for many-to-many asynchronous networks structures and to try to classify a given network, based on those statistics, into different categories.

The networks will be the discussions in [Reddit](https://www.reddit.com). Each discussion will create a comment network (i.e. the tree created by the comments in the discussion) and an author network (i.e. the graph created by the authors of the comments, linked if the replied to each other).

It has been chosen to focus on two categories (i.e. two subreddits). As a starting point, the two subreddits will be very different two enhance the inter-separation, and in this case will be ["puppies"](https://www.reddit.com/r/puppies/) and ["PoliticalDiscussion"](https://www.reddit.com/r/PoliticalDiscussion/).

The statistics analyzed are focused on three macro categories: the graph features derived by the author graph, the tree features from the comment trees and some time features from the life span of the discussion. Each feature will be analized more in detail. 

### 2. Data Retrieving and Networks creation

We chose to use Reddit because it has the best APIs for retrieving data, and that it is actually possible to fetch all the comments and the discussions with less restrictions with respect to other social networks. For this reason, a huge amount of data is available.

In this case, I tried two different approaches: fetch the data needed with the [APIs](https://www.reddit.com/dev/api/) by Reddit and retrieve the data needed from [historical databases](https://files.pushshift.io/reddit/).

In this notebook, I show how to use the first method. This method have been reached after numerous attempts.

In this notebook, a second method is used to retrieved the data. In particular, the data is fetched from databases updated every month of all the submissions done on subreddit. From those databases is possible then to retrieve the discussions and filter the wanted.

The networks are then created by linking the nodes (i.e. comments or authors) by the replies of each comment in the discussion. All these processes are described in the notebooks above. 

This section took a lot of time to be completed. The first method allows for a better control of the data fetched and a finer customisation. On the other hand, limits on the number and frequency of request actios make this system not scalable for big amount of data. With the second method, all the submissions of a month are downloaded and it is possible then to filter only the subreddits of interest. In this way there is a big waste of resources but the entire process is faster if there is the necessity of having data for several months and a big amount of submissions.

This section gave me the possibility to study and work with the APIs in general and for Reddit in particular. In addition, it allowed me to work with json files and the networkx library.

### 3. Statistics analysis

In this section we enter in the hot part of the project. While creating the networks, a number of features have been computed and stored. In particular, for each submission, three categories of features have been collected:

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
  
This notebook plots the histograms for each feature.

Many different steps contributed to the final result. In particular, many efforts have been focused on the choice of the submissions to filter out. If initially the idea was to take all the submissions, independently on the number of comments, we progressively gave more importance to this factor and eventually we greatly relied on it.

In particular, the procedure followed is the one described [here!!!!!] (where "cascade" is our submissions, "false-news" and "true-news" are the two categories "puppies" and "PoliticalDiscussion" and "size" is the number of comments) *To create a size-matched corpus of cascades, we consider each true-news cascade and randomly sample a matching cascade of false news, uniformly at random with replacement, from the set of false-news cascades of the same size. If no false- news cascade of the same size exists (an occurrence affecting only a relatively small fraction of cascades in both datasets, but not necessarily in a more general setting), the true cascade is not included in the subsampled cascade corpus. We refer to this process as matching false cascades to true cascades. The result is two subsampled cascade corpuses with the exact same distribution of sizes; the included cascade sizes are a subset of the cascade sizes in the original datasets.*"

A detailed representation of all the features can be found in this notebook. Below, the most interesting features are shown.


<p align="center">
<img src="https://raw.githubusercontent.com/GiovanniGr/SpecialCourseSocialVisualization/main/images/temporal.png" alt="Material Bread logo" align="center">
</p>
<p align="center">
Fig. 1: Temporal histogram of the number of comments during time for the subreddits
</p>

In Fig. 1, it can be see the distribution of the comments written in 2 years for "puppies" and "PoliticalDiscussion" subreddits. The histograms show that the number of comments for PoliticalDiscussion is higher than for puppies. Moreover, while the distribution for puppies is constant over time, for PoliticalDiscussion it presents clearly some peaks. These correspond to some popular political event. As the starting point is the 1st. June 2019, 