## NEXT Overview

NEXT is a framework for running active learning experiments--that is,
machine learning experiments that cleverly decide what question to ask
next.

### NEXT Architecture

**Applications:** The fundamental notion in NEXT is an **application**, which
corresponds to a particular machine learning task such as
classification or ((another example)).

**Algorithms:** The particular mathematical computations that an application uses to
choose the next question to ask are contained in that application's
various **algorithms**.  For example, an implementation of active SVM
could be an *algorithm* for the NEXT classification *application*.

**Experiments:** After you get NEXT is running, you can then start up an **experiment**
which is an instance of a particular application that can serve
queries and receive and process responses to those queries.  For
example, one running experiment might serve pages that look like this:

![Example of cardinal bandits experiment](https://github.com/nextml/caption-contest-data/blob/master/adaptive-only-contests/528/example_query.png)

**The five functions:** To this end, every application supports five functions:

* `initExp`: This function starts a new experiment using supplied
  initial parameters (e.g. the objects we are classifying and the list
  of possible classes)

* `getQuery`: This function returns the next question that the user
  should answer

* `processAnswer`: This function is called when the user answers a
  question

* `getModel`: This function returns the current best guess for the
  final answer (whatever that means for a given application) using the
  information it has received thus far (e.g. the current guess for the
  classification of all the objects)

* `getStats`: This function is used to access any information that was
  stored during the course of the experiment, such as timing
  information (to help analyze whether the system is being overloaded
  with too many queries), the current state of the predictive model
  generated from the experiment, as well as other information specific
  to the application.

### NEXT system overview

In the top-level NEXT directory, you find five folders:

* `/ec2`: This folder contains scripts that will take your Amazon AWS
  credentials and start a machine on EC2 running NEXT.  You can learn
  how to use these
  [here](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-EC2-Launch)

* `/examples`: This follder contains scripts that will take in the
  hostname of a machine running NEXT (such as a machine started with
  the scripts mentioned above).  A tutorial covering how to use these
  is
  [here](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Running-an-Experiment)

* `/apps`: This folder contains all of the applications built into
  NEXT.  If you want to add an algorithm, you will put it in a new
  directory inside this folder.  A tutorial 

* `/next`: NEXT internals live here.  

* `/local`: This folder contains some experimental scripts for
  launching NEXT on a non-EC2 machine (with the right permissions,
  dependencies installed, etc.)

## DELETE EVERYTHING AFTER THIS LINE

******************************

### Application components

An application consists of many pieces, each of which lives in a separate file (or set of files): 

* One or more **algorithms** (as above)
* A **yaml configuration file** describing the required inputs to the four functions 
* The **main application code**, which includes:
  * Four functions corresponding to the algorithm functions each of which:
    * Receives inputs that conform to the specification in the configuration file
    * Decides which algorithm to invoke
    * Passes the inputs on to the selected algorithm
    * Aggregates statistics on algorithm behaviour/timing
* A **target manager**: Which is a piece of code to manage the objects you are asking the questions about (whether pictures with metadata, strings, or some more complex object)

Optionally, an application may also include: 

* **Widgets**: Interactive web pages to allow users to answer queries
* **Dashboards**: Web pages to display graphs of the timing information and generated models

## Internals

NEXT itself consists of several major components: 

* A **REST API**: NEXT runs a server that has the ability to take HTTP requests such as `your.next.server.com/<experiment_id>/getQuery` and return the response from the appropriate algorithm in JSON format.
* A **database**: NEXT runs a database in which information about queries may be stored.  For example, your application will send a query in response to a `getQuery` call.  When it later gets a corresponding processAnswer call, it needs to have stored the queries it sent out so that it can match up the answer with the query and update itself accordingly.
* A **butler**: To aid in accessing the database, all application and algorithm code has access to a "butler" object, which provides easy access to all data stored in the database, as well as the ability to start up secondary jobs in the background.