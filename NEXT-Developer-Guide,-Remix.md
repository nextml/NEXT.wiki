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

We will start with applications, since the internals and the algorithms exist solely to support the applications.

### Applications
1

### Algorithms


### Internals


## Running NEXT in dev mode on EC2
## Adding a new algorithm to an existing application
## Add a new application

### Application Structure

A NEXT application is We will walk through the construction of a new app called FooApp.  This is an applica

An application consists of two major pieces: 



## NEXT internals