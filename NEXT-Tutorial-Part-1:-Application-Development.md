Throughout this document, we shall be referring to NEXT concepts, which are introduced in the [overview](https://github.com/nextml/NEXT/wiki/NEXT-Overview), which we highly recommend you read first.

A NEXT application corresponds (roughly) to an experimental setup.  The components (in no particular order, for the moment) involved are: 

* Algorithms
* Configuration file
* Target manager
* Application functions

We'll be walking through the source code of the pool-based binary classification (henceforth, PBBC) app as an example.  

## Step 0: Identify your use-case

Your application will be designed for a particular situation.  In PBBC, the situation is: We show the user a string and they respond with a "yes" or "no" answer.  For example, we might run an experiment trying to learn images contain cats.  In this experiment, we show a person a sequence of images and, for each one, ask them whether the images has a cat in it.  After every question they answer, the algorithm will decide what image to show them next.

## Step 1: Write some algorithms for your use-case

Recall that an algorithm consists of 4 basic functions: 

* `initExp`: Receive the initial parameters with which to run an experiment
* `getQuery`: Get the next question to ask
* `processAnswer`: Receive an answer to a question
* `getModel`: Provide its guess for the answer using the information it has received thus far

When we're writing an algorithm, 

* `getQuery` will be the function in which we have the code to cleverly select the next query to ask about (e.g. to maximise the amount of information acquired from the query).  
* `processAnswer` will be the function that is called when an answer comes back from the user.  In this function, we will store the answer and may possibly perform some computation to help improve our guesses about future classifications.
* `getModel` will return the classifier (appropriately specified) as best we can compute it from the data obtained thus far
* `initExp` will be called at the start of the experiment.

### `initExp`: 

A PBBC 


## Step 2: 