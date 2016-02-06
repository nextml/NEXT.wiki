# Developer Guide

## Table of contents
* [Developer Guide](#developer-guide)
  * [Architecture](#architecture)
  * [Running NEXT in dev mode on EC2](#running-next-in-dev-mode-on-ec2)
  * [Adding a new algorithm to an existing application](#adding-a-new-algorithm-to-an-existing-application)
  * [Add a new application](#add-a-new-application)
  * [NEXT internals](#next-internals)
    * [Docker](#docker)
    * [API](#api)
    * [Database](#database)
      * [Database Hierarchy](#database-hierarchy)
      * [Database client](#database-client)
      * [Logging client](#logging-client)
      * [Resource Client](#resource-client)
    * [Job queue management](#job-queue-management)
      * [Asynchronous versus synchronous](#asynchronous-versus-synchronous)
      * [Celery workers and the database](#celery-workers-and-the-database)
      * [Configuration](#configuration)

## Architecture and Goals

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

* One or more algorithms (as above)
* A configuration file describing the required inputs to the four functions 
* The main application code, whose jobs are:
  * To take inputs precisely as described in the configuration file and pass them on to the functions in the algorithms
  * To aggregate statistics on algorithm behaviour

Optionally, an application may also include: 

* **Widgets**: Interactive web pages to allow users to answer queries
* **Dashboards**: Web pages to display graphs of the timing information and generated models

### Internals

NEXT itself consists of several major components: 

* A REST API: NEXT runs a server that has the ability to take HTTP requests such as `your.next.server.com/<experiment_id>/getQuery` and return the response from the appropriate algorithm in JSON format.
* A database: NEXT runs a database in which information about queries may be stored.  For example, your application will send a query in response to a getQuery call.  When it later gets a corresponding processAnswer call, it needs to have stored the queries it sent out so that it can match up the answer with the query and update itself accordingly.
* A **butler**: To aid in accessing the database, all application and algorithm code has access to a "butler" object, which provides easy access to all data stored in the database, as well as the ability to start up secondary jobs in the background.

## Running NEXT in dev mode on EC2
## Adding a new algorithm to an existing application
## Add a new application

### Application Structure

A NEXT application is We will walk through the construction of a new app called FooApp.  This is an applica

An application consists of two major pieces: 



## NEXT internals