![Example of cardinal bandits experiment](https://github.com/nextml/caption-contest-data/blob/master/adaptive-only-contests/528/example_query.png)



In this tutorial, we will walk through the implementation of
PoolBasedBinaryClassification.

The application has its own directory,
`/apps/PoolBasedBinaryClassification`, which is where all the
application-specific code goes.  

This directory looks like: 

```
PoolBasedBinaryClassification.py
PoolBasedBinaryClassification.yaml
algs
  Algs.yaml
  RandomSamplingLinearLeastSquares/
    RandomSamplingLinearLeastSquares.py    
dashboard/
  Dashboard.py
  PoolBasedBinaryClassification.html
tests/
  test_api.py
widgets/
  getQuery_widget.html
```

The components of the application are: 

* [Algorithms](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Algorithms), found in the `/algs` directory
* [Application interface](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-interface), found in `PoolBasedBinaryClassification.yaml`
* [Application code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Code), found in `PoolBasedBinaryClassification.py`
* [Widgets](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Widgets), found in `widgets/`.
* [Dashboard](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Dashboard), found in `dashboard/`