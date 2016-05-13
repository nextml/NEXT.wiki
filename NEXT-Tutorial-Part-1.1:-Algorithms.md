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

The first argument to all these functions is a `butler` object, and the remaining arguments 

We will implement two algorithms:

* **Round Robin**, in which we will start each participant off with a
  random question and then will cycle that participant through the
  images in a pre-defined order thereafter.

* **Equal Sampling**, which will present to each participant the image
  about which the fewest questions have theretofore been answered.  If
  there are multiple such, then we will select one of them at random.

### Round Robin

The code for this algorithm would go in
`/next/apps/Apps/PoolBasedBinaryClassification/algs/RoundRobin/RoundRobin.py`,
and will contain one class with (at a minimum) the main four functions:

```
class RoundRobin:
   def initExp(self, butler, ...):
      ...
   def getQuery(self, butler, ...):
      ...
   def processAnswer(self, butler, ...):
      ...
   def getModel(self, butler, ...):
      ...
```

#### `initExp`:

Because we're going to be cycling through the images, we need in this
algorithm to know how many images there are.  This function will be
the place to get that information and store it for future reference.
The mechanism for storing and accessing stored data in NEXT is called
the butler.

The full set of features of the butler is documented in the [Butler
API](NEXT-Reference:-Butler.md).  To store data that is global to our
algorithm, we use the `butler.algorithms` collection, with its `set`
and `get` functions.

```
   def initExp(self, butler, n=0):
      butler.algorithms.set(key='n', value=n)
```

This will store the argument `n` in a way so that, later, we can
access it from elsewhere in the algorithm with
`butler.algorithms.get(key='n')`.

You might ask: "Why can I not just save `n` using `self.n = n`?"  The
answer is that NEXT will usually be run with many instances of the
same code running in multiple processes or possibly even on multiple
computers.  So to guarantee future access to data, we have to store it
in a database that is shared across all these processes.  This is
precisely the job of the butler.

#### `getQuery`: 

`getQuery` always takes as an argument a dictionary `participant_doc`,
which contains all the information about the participant who is
requesting a query.  Principally, it contains a `participant_uid` key,
which references a string that uniquely identifies that participant.
(NB: this identifier is not associated with a person but with a
session, so if they refresh the page they will be assigned a new
`participant_uid`).  For our purposes we do not require any further
arguments, so the function begins:


```
   def getQuery(self, butler, participant_doc):
      ...
```

Now, the logic will be:

* If we have not seen this participant before, pick a random number up
  to our stored `n` and store that as this participant's current image
  index.

* Then, regardless of whether this participant is new or not, return
  their current image index.

We'll store the image index for each participant in the
`butler.participants` collection using something like:

`butler.participants.set(uid=participant_uid, key='image_index', value=image_index)`

Thus we can tell if a participant exists by checking `'image_index' in participant_doc`:


```
   def getQuery(self, butler, participant_doc):
      participant_uid = participant_doc['participant_uid']
      if not 'image_index' in participant_doc:
         n = butler.algorithms.get(key='n')
	 # we need to have import random, time at the top of the file
	 random.seed(time.time())
	 i = random.randInt(0,n)
	 butler.participants.set(uid=participant_uid, key='image_index', value=i)
      else:
         i = participant_doc['image_index']
      return i
```

This index will be processed by the [application
code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial-Part-1.3:-Application-Code)
before being sent to the user.  That is where the index will be used
to look up an actual image.

#### `processAnswer`: 

When we get a response, the [application
code](https://github.com/nextml/NEXT/wiki/NEXT-Tutorial-Part-1.3:-Application-Code)
will handle it first and will pass on to the algorithm whatever
arguments are needed by the algorithm.  In particular, we can make
this function take whatever arguments we need. Certainly, we need to
know what participant answered the question, but we don't actually
need much more than that.

This function is expected to return a boolean: True if the answer was
valid, and False otherwise.

The logic then will then be: As long as `image_index` is present for
this participant, simply increment it modulo `n` and return True.
Otherwise, return False.  To wit: 

```
   def processAnswer(self, butler, participant_doc):
      if not 'image_index' in participant_doc
         return False
      participant_uid = participant_doc['participant_uid']
      n = butler.algorithms.get(key='n')
      i = (participant_doc['image_index']+1)%n
      butler.participants.set(uid=participant_uid, key='image_index', value=i)
      return True
```

#### `getModel`:

`getModel` is intended to return the data that is used to generate the
queries.  Most often, it will be more interesting than in this
example.  Here, we use the participant image_index values to generate
queries, so a dictionary of all participants and their corresponding
image_index values could comprise the model: 

```
   def getModel(self, butler):
      return {p['participant_uid']:p['image_index'] for p in butler.participants.get() if 'image_index' in p}
```

### Equal Sampling

The code for this algorithm would go in
`/next/apps/Apps/PoolBasedBinaryClassification/algs/EqualSampling/EqualSampling.py`,
and will again contain one class with (at a minimum) the main four
functions:

```
class EqualSampling:
   def initExp(self, butler, ...):
      ...
   def getQuery(self, butler, ...):
      ...
   def processAnswer(self, butler, ...):
      ...
   def getModel(self, butler, ...):
      ...
```

#### `initExp`: 

Again, we will only need to receive the number of images `n` in order
to initialise this algorithm.  However we will also need to create an
array for how often we have received data about each image, so we will
not only store `n`, but also an array of `n` 0's which we shall modify
as the experiment progresses:

```
   def initExp(self, butler, n=0):
      butler.algorithms.set(key='n', value=n)
      butler.algorithms.set(key='answers', value=[0 for i in range(n)])
```

#### `getQuery`: 

To get a query, we don't have to care about the participant for this
algorithm--we may simply pick a random index out of 

```
   def getQuery(self, butler, participant_doc):
      answers = butler.algorithms.get(key='answers')
      smallest = min(answers)
      # Make sure to import random at the top of the file
      random.seed(time.time())
      return random.choice([i for i in range(n) if answers[i] = smallest])
```

#### `processAnswer`: 

The only thing we'll care about for the answer that comes back is
which index it is about.  Then we will return True.  If the index is
outside the valid range, return False

```
   def processAnswer(self, butler, query_index=-1):
      n = butler.algorithms.get(key='n')
      if not (0 <= query_index and query_index < n):
         return False
      answers = butler.algorithms.get(key='answers')
      answers[query_index] += 1
      butler.set(key='answers',value=answers)
      return True
```

#### `getModel`:

Here, the model that we use to generate queries is the list of number
of answers received for each index.  Thus we can just return that:

```
   def getModel(self, butler):
      return butler.algorithms.get(key='answers')
```
