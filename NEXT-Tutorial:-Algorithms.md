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

If a script exists on your own machine that simulates a user responding, it may very roughly look like

``` python
## Arguments to all functions very rough; not exact at all
# init the algorithm. Set/compute all variables
initExp()

# the user will answer 100 questions
for n in range(100):
    query = getQuery()  # ask the user a question. can use all previous queries.
    reward = random_reward(query)  # this is handled by the "app" (e.g., DuelingBandits)
    processAnswer(reward)  # maybe update variables, etc

# view the results (in NEXT, this is on the dashboard)
getModel()
```

This is how converting simulation code to NEXT code goes; do this step first.
