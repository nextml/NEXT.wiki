Before you start trying to develop a new application in NEXT, we recommend that you go through the [Overview](), make sure you can [launch an instance of NEXT](),  and run one of the existing example applications. It is always easier to modify existing application code compared to writing an application from scratch, so we recommend exploring the current applications and seeing if your use case is an easy modification of one of them. Either way, this development tutorial will walk you through the main components of what is contained in an NEXT application.

![Example of cardinal bandits experiment](https://github.com/nextml/caption-contest-data/blob/master/adaptive-only-contests/528/example_query.png)

In this tutorial we will walk through the implementation of the PoolBasedBinaryClassification application in NEXT. Before we delve into the code, let's being with a quick motivation of the components involved.

Let's informally discuss the components involved in creating a simple binary classification application and what the necessary inputs and outputs should be. For starters, assume there is a set of targets we plan to classify, perhaps a set of images, or text snippets. For simplicity, we assume that each targets corresponds to a d dimensional feature vector and the labels are either 1 or -1. 

To initialize a classification experiment, we need to create an application that takes as inputs the set of targets and their associated feature vectors. We also need an algorithm to learn a classifier from a set of labelled data. NEXT is a platform to deploy active algorithms, so we also assume that the algorithm is active. 

To obtain labels for our targets, we need the ability for potential labellers (real life humans most of the time) to request labels, and return answers. Many times we want to make life easier for labellers by providing a web interface for them to do this. So we need to specify the interface we want potential users (classifiers) to use. This interface could include instructions, a limit on the number of queries, a potential debrief, etc. Finally, we need the ability to monitor the progress of our experiment through a dashboard. This includes a way to track the number of queries answered, the kinds of memory and processor resources our algorithms are taking, the time it takes to update our model, and the performance of our model on a potential test set.

All of these components described above are bundled together into a NEXT application. In this tutorial we show you how to develop an application in NEXT starting with a specification of the interface (i.e. telling NEXT about targets), to the development of algorithms, widgets that can be served to the user and a dashboard. Let's dive in!

** Application File Layout **



Every application in NEXT conforms to a fixed directory layout, and the associated application files must be located in `apps` directory at the top level of the NEXT repository. So for instance, the `PoolBasedBinaryClassification` application files are located in `apps/PoolBasedBinaryClassification`.

This directory contains: 
```
PoolBasedBinaryClassification.yaml
PoolBasedBinaryClassification.py
algs/
  Algs.yaml
  RandomSamplingLinearLeastSquares/
    RandomSamplingLinearLeastSquares.py  
widgets/
  getQuery_widget.html  
dashboard/
  Dashboard.py
  PoolBasedBinaryClassification.html
tests/
  test_api.py
```

A high level overview of these components is as follows:
* `PoolBasedBinaryClassification.yaml`: In this yaml file, we specify and document the interface, for each of the major NEXT api functions, namely `initExp`, `getQuery`, `processAnswer`, `getModel`, `getStats` contained in the main application file, `PoolBasedBinaryClassification.py`. So for example, this interface specifies that the `initExp` function needs to accept targets. [Learn more about the application interface](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Interface). 
* `PoolBasedBinaryClassification.py`: This is the main application file and contains the majority of the code that stores the [targets](), calls [algorithms](), runs [asynchronous jobs](), updates [internal models](), initializes [internal variables](), among other tasks.
[Learn more about the application code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Code)
* `algs/Algs.yaml`: Analogous to `PoolBasedBinaryClassification.yaml`, this file defines the interface for the four algorithm functions `initExp`, `getQuery`, `processAnswer`, and `getModel`, which get called by the corresponding functions in `PoolBasedBinaryClassification.py` and are defined in the algorithm files.  
* `algs/RandomSamplingLinearLeastSquares/RandomSamplingLinearLeastSquares.py`: This is the algorithm file for the specific algorithm called RandomSamplingLinearLeastSquares, which implements the interface from `Algs.yaml`.  In general, one can define several different algorithms for a given application, and these files are where all the mathematics and model updates happen.  [Learn more about developing algorithms](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Algorithms).
* `widgets/getQuery_widget.html`: As explained in the overview and discussed above, widgets are a graphical, more user-friendly interface for displaying queries. This file is an HTML template that specifies how a query for the PoolBasedBinaryClassification app should appear.
[Learn more about writing widgets](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Widgets).
* `dashboard/Dashboard.py`: By default NEXT provides a dashboard with plots for monitoring frequency and timing of api calls. However other app specific visuals (each of which has it's own `stat_id`), such as model accuracy, embeddings, or rankings are also important to put on the dashboard. `Dashboard.py` is where all additional `stat_id`'s beyond the defaults are defined. For this app, `Dashboard.py` defines one additional `stat_id`, `test_error_multiline_plot` that returns the data needed to generate a test error plot versus number of answered queries.
* `dashboard/PoolBasedBinaryClassification.html`: This is the HTML representation of the dashboard `stat_id`'s for display. We use the `mpld3` library and provide many examples of plot types.
[Learn more about dashboards](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Dashboard).
* `tests/test_api.py`: The `test_api.py` should use the python `requests` (or `urllib`) library for testing each application API endpoint. The test file can also be used for load testing and model validation. 
[Learn more about tests] (https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Tests)

We recommend learning these components in order as specified in the sidebar.
