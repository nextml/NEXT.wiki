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

* Receive the initial parameters with which to run an experiment (e.g. what are the objects it should ask about)
* Get the next question to ask
* Receive an answer to a question
* Provide its guess for the answer using the information it has received thus far

These are implemented in four functions that any algorithm in NEXT must have: 

* initExp: The function by which 
* getQuery: The function that returns the next question to ask.
* processAnswer: The function by which the user's answer is provided to the algorithm.
* getModel: 

### Applications

An "application" refers to any particular experimental setup, such as "show the user two images and ask them to choose which is better" (which is the Dueling Bandits application that comes with NEXT) or "show the user an image and ask them to select which of several text descriptions best matches it" (the Cardinal Bandits application).  

An application consists 

### Algorithms


### Internals


## Running NEXT in dev mode on EC2
## Adding a new algorithm to an existing application
## Add a new application

### Application Structure

A NEXT application is We will walk through the construction of a new app called FooApp.  This is an applica

An application consists of two major pieces: 



## NEXT internals