NEXT is a system that makes it *easy* to develop, evaluate, and apply
active learning. The purpose of this wiki is to provide tutorials and
documentation for NEXT users.

NEXT users are either

* algorithm developers that want to use/test/evaluate some algorithm. These 
algorithms should fit into an existing interface (e.g., pairwise comparisons)
 and have their inputs and outputs specified exactly by `Algs.yaml`.
* application (or interface) developers that determine the type of question
 being asked the user (e.g., pairwise comparisons vs triplets).

We anticipate NEXT users being primarily algorithm developers.

### Tutorial

This tutorial will walk through creating and deploying a NEXT application

1. [Overview](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Overview): Start here to get a broad overview of the concepts and components involved in NEXT
2. [Launching on EC2](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-EC2-Launch): One way to deploy a NEXT application is on Amazon's EC2
    * [EC2 account quick start], a short guide about how to interact with AWS and obtain the key pair/secret access key/etc.
3. [Run an Experiment](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Running-an-Experiment): Once NEXT is running, we want to launch an experiment

### Documentation
An *application* defines the interface the user sees: should they answer
pairwise comparisions or triplets?

An *algorithm* decides which target index to show the user.

1. [Algorithm
   development](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithms):
   Algorithms are the mathematical heart of an appliction. Here we describe the
   basics of an algorithm and how one may adapt for NEXT.
  * [Arguments](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-Arguments):
    We verify that all arguments and return statements to algorithms take a
    particular form.
  * [Example](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-Example):
  We have developed an example algorithm for use in NEXT.
3. [Application development](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Development): Here we cover the steps to writing a NEXT application
  * [Interface](https://github.com/nextml/NEXT/wiki/Next-Tutorial:-Interface): The interface defines your application's required inputs and outputs
  * [Application Code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Code): The application code itself is the glue that allows a single uniform interface across many algorithms within an application
  * [Widgets](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Widget): Widgets are HTML pages that display NEXT queries
  * [Dashboard](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Dashboard): Dashboards are HTML pages that display any desired statistics about your application, including monitoring and timing information as well as mathematical statistics such as a computed embedding
4. [Debugging](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Debugging): If your code does not work, here's how we debug it

[EC2 account quick start]:https://github.com/nextml/NEXT/wiki/NEXT-Reference:-AWS-Account-Quickstart

### Dataflows

* [initExp](https://github.com/nextml/NEXT/wiki/NEXT-Dataflow:-initExp)
* [getQuery](https://github.com/nextml/NEXT/wiki/NEXT-Dataflow:-getQuery)
* [processAnswer](https://github.com/nextml/NEXT/wiki/NEXT-Dataflow:-processAnswer)
* [getModel](https://github.com/nextml/NEXT/wiki/NEXT-Dataflow:-getModel)

### Reference

* [Butler API](https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Butler): The Butler is the mechanism for storing and accessing stored data in a NEXT application
* [Base Interface](https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Required-Inputs): All NEXT applications must implement this basic interface (and may extend it)
* [AWS Account Quickstart](https://github.com/nextml/NEXT/wiki/NEXT-Reference:-AWS-Account-Quickstart): How to get set up with an Amazon Web Services account

### Builtin Apps Documentation

* [PoolBasedTripletMDS](https://github.com/nextml/NEXT/wiki/NEXT-Apps:-PoolBasedTripletMDS)
* [DuelingBanditsPureExploration](https://github.com/nextml/NEXT/wiki/NEXT-Apps:-DuelingBanditsPureExploration)
* [CardinalBanditsFeatures](https://github.com/nextml/NEXT/wiki/NEXT-Apps:-CardinalBanditsFeatures)
* [CardinalBanditsPureExploration](https://github.com/nextml/NEXT/wiki/NEXT-Apps:-CardinalBanditsPureExploration)
