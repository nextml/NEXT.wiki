## NEXT Overview

NEXT consists of three main layers of code: 

* [Applications](#applications): An application corresponds to a specific machine learning task, such as classification. 
* [Algorithms](#algorithms): A specific implementation of an active (or passive) learning _algorithm_ for a specific machine learning application. For example, a pool based active SVM[[insert link]] is an _algorithm_ for a classification application.
* [Internals](#internals): 

## Algorithms

### What is an Algorithm in NEXT?

An **algorithm** in NEXT is the code that implements an active learning algorithm.  Usually, this is an algorithm that asks questions to users in order to learn about something, and that can intelligently decide what question to ask next in order to get the most information.  

### Algorithm Functions

Every algorithm must include four basic functions: 

* `initExp`: Receive the initial parameters with which to run an experiment (e.g. what are the objects it should ask about)
* `getQuery`: Get the next question to ask
* `processAnswer`: Receive an answer to a question
* `getModel`: Provide its guess for the answer using the information it has received thus far

## Applications

### What is an Application in NEXT?

An **application** is code that implements a particular experimental setup.  For example: 

* "Show the user two images and ask them to choose which is better" (the built-in Dueling Bandits application)
* "Show the user an image and ask them to select which of several text descriptions best matches it" (the Cardinal Bandits application).  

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