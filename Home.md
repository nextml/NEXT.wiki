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

This tutorial will walk through creating and deploying a NEXT application.

1. [Overview](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Overview): Start here to get a broad overview of the concepts and components involved in NEXT
    * [Data flow diagram](https://github.com/nextml/NEXT/wiki/Arguments) of all the NEXT components. This details when specific arguments are called, where their arguments and return statements are specified and how the user interacts with the system.
2. [Launching on EC2](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-EC2-Launch): One way to deploy a NEXT application is on Amazon's EC2
    * [Launching on EC2 via AMI], a method that require installation of Python.
    * [EC2 account quick start], a short guide about how to interact with AWS and obtain the key pair/secret access key/etc.
    * [Launching locally], a readme in `local/`. The primary development has been launching experiment with Amazon AWS but we do provide some resources for launching locally.
3. [Run an Experiment](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Running-an-Experiment): Once NEXT is running, we want to launch an experiment

**Visit `[next-url]:8000/home` to view more documentation** including the arguments to pass to each app for the various functions. `:8000/home` also includes links to the experiment list, the NEXT homepage, these docs and probably a couple other pages.

When launching on Amazon EC2, `[next-url] = ec2-...-amazonaws.com` and when launching on localhost, `[next-url] = localhost`.

[Launching locally]:https://github.com/nextml/NEXT/tree/master/local
[Launching on EC2 via AMI]:https://github.com/nextml/NEXT/wiki/Launching-on-EC2-via-AMI

### Development tutorial
* An *application* defines the interface the user sees: should they answer
pairwise comparisions or triplets?
* An *algorithm* decides which target index to show the user.
* *Targets* are the items a user sees, with potentially more information (e.g., both
a filename and a feature vector for that target).

1. [Develop new application]: Here we cover the steps to writing a NEXT application
  * [Algorithm]: We describe how an algorithm is called.
  * [Interface]: The interface defines your application's required inputs and outputs
  * [Application Code]: The application code itself is the glue that allows a
    single uniform interface across many algorithms within an application
  * [Widgets]: Widgets are HTML pages that display NEXT queries
  * [Dashboard]: Dashboards are HTML pages that display any desired statistics
    about your application, including monitoring and timing information as well
    as mathematical statistics such as a computed embedding
  * [Writing your own
    application](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-New)
  * [Testing]: We document how to test your application.
2. [Add algorithms to existing application]:
   Here we cover adding an algorithm to an existing app and  describe the
   basics of an algorithm and how one may adapt an existing algorithm for NEXT
   use (including a brief description of the arguments).
  * To develop an algorithm we need 4 functions: [initExp], [getQuery],
    [processAnswer], [getModel]. We describe what how these function operatate
    and what they do.
  * [Example]: We have developed an example algorithm for use in NEXT.
3. [Debugging]: If your code does not work, here's how we debug it
4. [FAQ]: Frequently asked questions of the form "How do I do...?"

[Testing]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Tests
[Develop new application]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Development
[Interface]:https://github.com/nextml/NEXT/wiki/Next-Tutorial:-Interface
[Application Code]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Application-Code
[Widgets]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Widget
[Dashboard]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Dashboard
[Add algorithms to existing application]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithms
[Algorithm]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-interface
[initExp]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-initExp
[getQuery]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-getQuery
[processAnswer]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-processAnswer
[getModel]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-getModel
[Arguments]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-Arguments
[Example]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-Example
[Debugging]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Debugging
[FAQ]:https://github.com/nextml/NEXT/wiki/FAQ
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