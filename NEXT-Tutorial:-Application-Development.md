Throughout this document, we shall be referring to NEXT concepts, which are introduced in the [overview](https://github.com/nextml/NEXT/wiki/NEXT-Overview), which we highly recommend you read first.

A NEXT application corresponds to a kind of experiment, such as "I
want to show people images and have them select a label for the image
out of a few choices".

![Example of cardinal bandits experiment](https://raw.githubusercontent.com/nextml/caption-contest-data/master/adaptive-only-contests/523/example_query.png)

NEXT has a few applications built in, which can be found in `/next/apps/Apps`:

* `PoolBasedTripletMDS`: "Here is an object (image, text, whatever);
  which of these other two objects is more similar to it?"

* `PoolBasedBinaryClassification`: "Here is an object and a
  description.  Choose 'yes' or 'no' according to whether the object
  satisfies the description (for example, "Here are a bunch of
  pictures; say whether each one has a cat in it").

* `CardinalBanditsPureExploration`: "Here is an object; rate it on a
  scale of 1-10"

* `DuelingBanditsPureExploration`: "Here are two objects; pick one of
  them (according to some specified rule)."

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
