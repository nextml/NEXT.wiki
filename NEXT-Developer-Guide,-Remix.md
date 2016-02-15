TODO: 

* Document the [butler](Butler)
* Include data-flow diagrams
* do_not_ask_list

# Overview

## Table of contents
* [Overview](#developer-guide)
  * [NEXT Architecture](#next-architecture)
  * [How to add a new algorithm to an existing application](#how-to-add-a-new-algorithm-to-an-existing-application)
  * [How to add a new application to NEXT](#how-to-add-a-new-application-to-next)

## NEXT Architecture

NEXT consists of three main layers of code: 

* Internals
* Applications
* Algorithms

We will start from the bottom up with algorithms.

### Algorithms

An "algorithm" in NEXT is the code that implements an active learning algorithm, i.e. an algorithm that asks questions to users in order to learn about something, and that can intelligently decide what question to ask next in order to get the most information.  To this end, an algorithm must support four basic operations: 

* `initExp`: Receive the initial parameters with which to run an experiment (e.g. what are the objects it should ask about)
* `getQuery`: Get the next question to ask
* `processAnswer`: Receive an answer to a question
* `getModel`: Provide its guess for the answer using the information it has received thus far

We will cover how to implement these functions in a later section, but broadly speaking, their inputs and outputs are mostly unconstrained.

### Applications

An "application" refers to any particular experimental setup, such as "show the user two images and ask them to choose which is better" (which is the Dueling Bandits application that comes with NEXT) or "show the user an image and ask them to select which of several text descriptions best matches it" (the Cardinal Bandits application).  

An application consists of many pieces: 

* One or more **algorithms** (as above)
* A **yaml configuration file** describing the required inputs to the four functions 
* The main application code, whose jobs are:
  * To take inputs precisely as described in the configuration file and pass them on to the functions in the algorithms
  * To aggregate statistics on algorithm behaviour
* A **target manager**: Which is a piece of code to manage the objects you are asking the 

Optionally, an application may also include: 

* **Widgets**: Interactive web pages to allow users to answer queries
* **Dashboards**: Web pages to display graphs of the timing information and generated models

### Internals

NEXT itself consists of several major components: 

* A **REST API**: NEXT runs a server that has the ability to take HTTP requests such as `your.next.server.com/<experiment_id>/getQuery` and return the response from the appropriate algorithm in JSON format.
* A **database**: NEXT runs a database in which information about queries may be stored.  For example, your application will send a query in response to a getQuery call.  When it later gets a corresponding processAnswer call, it needs to have stored the queries it sent out so that it can match up the answer with the query and update itself accordingly.
* A **butler**: To aid in accessing the database, all application and algorithm code has access to a "butler" object, which provides easy access to all data stored in the database, as well as the ability to start up secondary jobs in the background.

## How to add a new algorithm to an existing application

An algorithm is implemented in a single python file which contains the four functions described above [above](#algorithms).  

## How to add a new application to NEXT

We will discuss the implementation of an application to run "cardinal bandits" type experiments.  These are experiments with 

### Application Structure

A NEXT application consists of 

### Algorithms

When implementing an algorithm: 

1. What pieces of information do I need to create an experiment with this algorithm?
For example, when working on a multi-armed bandits algorithm, you would need to know the number of arms.  
2. What does delivering a query to a user mean for your problem.  What information do you need to generate a query?
3. What does an answer look like?  For example, in the case of multi-armed bandits, it is the index of the arm pulled and the corresponding reward.
4. What is the internal representation of the model?

#### `initExp`

The data that comes in is the number of targets, the failure probability, and the standard deviation for the reward distribution on the arms.  Since we will need this information to generate queries and respond to answers, we store these in the database.  To do this, we use the butler, which is passed to every function in the algorithm as the first argument.  Indeed, the function is defined like:

```
  def initExp(self,butler,n,R,failure_probability):
```

Then, to store this information, we can use the [butler](Butler). When developing an algorithm you can use the methods of `butler.algorithms` (link).

```
    butler.algorithms.set('n',n)
    butler.algorithms.set('failure_probability',failure_probability)
    butler.algorithms.set('R',R)
    butler.algorithms.set('n',n)
    butler.algorithms.set('failure_probability',failure_probability)
    butler.algorithms.set('R',R)
    butler.algorithms.increment('total_pulls',0)
    for i in range(n):
      butler.algorithms.increment('Xsum_'+str(i),0.)
      butler.algorithms.increment('X2sum_'+str(i),0.)
      butler.algorithms.increment('T_'+str(i),0)
    return True
```

In this case, `Xsum_i` and `X2sum_i` will represent the mean and standard deviations of the rewards of the `i`th arm.
### `getQuery`

Again, the first input to our `getQuery` function will be the butler. But that is it! In an active learning system, the query that is served should be completely determined by the settings of the experiment and the model state at a given point. Don't worry, you will have a chance to manipulate the output of the `getQuery` call before sending the query to the user at the App level.

Here is an example of an implementation of `getQuery` in our case:

```
def getQuery(self,butler):
    n = butler.get('n')
    index = numpy.random.randint(n)
    return index
```
That's it!

### `processAnswer`
```
def getQuery(self,butler):
    n = butler.get('n')
    index = numpy.random.randint(n)
    return index
```



### `getModel`



### Configuration File

### Application Code

### Target Manager

### Widgets

### Dashboard