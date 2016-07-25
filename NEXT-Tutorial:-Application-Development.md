Throughout this document, we shall be referring to NEXT concepts, which are introduced in the [overview](https://github.com/nextml/NEXT/wiki/NEXT-Overview), which we highly recommend you read first.

A NEXT application corresponds (roughly) to an experimental setup.  The components (in no particular order, for the moment) involved are: 

* Algorithms
* Configuration file
* Target manager
* Application functions

We'll be walking through the source code of the pool-based binary classification (henceforth, PBBC) app as an example.  

## Step 0: Identify your use-case

Your application will be designed for a particular situation.  In PBBC, the situation is: We show the user a string and they respond with a "yes" or "no" answer.  For example, we might run an experiment trying to learn images contain cats.  In this experiment, we show a person a sequence of images and, for each one, ask them whether the images has a cat in it.  After every question they answer, the algorithm will decide what image to show them next.

## Steps 1-5

Once you have this, you will need to: 

* Step 1: Write algorithms for your application
* Step 2: Define an interface for your application
* Step 3: Write your application code
* Step 4: [optional] Create an HTML page to display queries from your application (a "widget")
* Step 5: [optional] Create an HTML page to display summary statistics and timing information taken from logs of your application's behaviour (a "dashboard")