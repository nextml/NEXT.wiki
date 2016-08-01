Before you start trying to develop a new application in NEXT, we recommend that you go through the overview and make sure you can launch an instance of NEXT and run one of the existing applications. It is always easier to modify existing application code compared to writing an application from scratch, so we recommend exploring the current applications and seeing if your use case is an easy modification of one of them. Either way, this development tutorial will walk you through the main components of what is contained in an NEXT application.

![Example of cardinal bandits experiment](https://github.com/nextml/caption-contest-data/blob/master/adaptive-only-contests/528/example_query.png)

Every application in NEXT conforms to a fixed directory layout, and the associated application files must be located in `next/apps/Apps` directory. In this tutorial, we will walk through the implementation of PoolBasedBinaryClassification and all it's files are in the directory,
`next/apps/Apps/PoolBasedBinaryClassification`.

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

The components of the application are: 
*`PoolBasedBinaryClassification.yaml`: In this yaml file, we specify and document the interface, for each of the major NEXT api functions, namely `initExp`, `getQuery`, `processAnswer`, `getModel`, `getStats` contained in the main application file, `PoolBasedBinaryClassification.py`.
~~[Application interface](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-interface), found in `PoolBasedBinaryClassification.yaml`~~
* `PoolBasedBinaryClassification.py`: This is the main application file and contains the majority of the code that stores [targets](), calls [algorithms](), runs [asynchronous jobs](), updates [internal models](), initializes [internal variables](), among other tasks. 

~~[Application code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Code), found in `PoolBasedBinaryClassification.py`~~
* `algs/Algs.yaml`: Analogous to `PoolBasedBinaryClassification.yaml`, this file defines the interface for the four algorithm functions `initExp`, `getQuery`, `processAnswer`, and `getModel`, which get called by the corresponding functions in `PoolBasedBinaryClassification.py` and are defined in the algorithm files.  
* `algs/RandomSamplingLinearLeastSquares/RandomSamplingLinearLeastSquares.py`: This is the algorithm file for the specific algorithm called RandomSamplingLinearLeastSquares, which implements the interface from `Algs.yaml`.  In general, one can define several different algorithms for a given application, and these files are where all the mathematics happens.  
~~[Algorithms](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Algorithms), found in the `/algs` directory~~
* `widgets/getQuery_widget.html`: As explained in the overview, widgets are a graphical, more user-friendly interface for displaying queries. This file is an HTML template that specifies how a query for the PoolBasedBinaryClassification app should appear.  
~~[Widgets](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Widgets), found in `widgets/`.~~
* `dashboard/Dashboard.py`: By default NEXT provides a dashboard with plots for monitoring frequency and timing of api calls. However other app specific visuals (each of which has it's own `stat_id`), such as model accuracy, embeddings, or rankings are also important to put on the dashboard. `Dashboard.py` is where all additional `stat_id`'s beyond the defaults are defined. For this app, `Dashboard.py` defines one additional `stat_id`, `test_error_multiline_plot` that returns the data needed to generate a test error plot versus number of answered queries.
* `dashboard/PoolBasedBinaryClassification.html`: This is the HTML representation of the dashboard `stat_id`'s for display. We use the `mpld3` library and provide many examples of plot types.
~~[Dashboard](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Dashboard), found in `dashboard/`.~~
* `tests/test_api.py`: The `test_api.py` should use the python `requests` (or `urllib`) library for testing each application API endpoint. The test file can also be used for load testing and model validation. See [tests]() to learn more about tests.
~~[Tests] (https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Tests), fount in `tests/`.~~