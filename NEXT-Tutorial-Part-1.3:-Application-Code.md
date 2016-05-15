## Step 3: Writing the Application Code

So now we have our algorithms--the purely mathematical pieces of code
that don't care whether we are asking questions about images or text
or sounds or whatever, and deal only with the index i (standing for
"the ith target") and the associated metadata.

On the other hand, NEXT requires that the calls to these functions
take in all kinds of data for logging and setup purposes.  The NEXT
system tries to take care of as much of this as possible for you by
default, but there will be one small piece of code required to glue
together the incoming, structured arguments dictionary with the
algorithm function calls.

This code goes in
`/next/apps/Apps/PoolBasedBinaryClassification/PoolBasedBinaryClassification.py`

``` python
import json
import next.utils as utils
import next.apps.SimpleTargetManager

class PoolBasedBinaryClassification():
    def __init__(self,db):
        self.app_id = 'PoolBasedBinaryClassification'
        self.TargetManager = next.apps.SimpleTargetManager.SimpleTargetManager(db)
    def initExp(self, ...):
       ...
    def getQuery(self, ...):
       ...
    def processAnswer(self, ...):
       ...
    def getModel(self, ...):
       ...
```

These functions all receive a Butler object as their first argument.
Beyond that, they all behave slightly differently, take slightly
different arguments, and their return values are treated specially,
depending on the function.  We describe all of these things now:

### `initExp`:

* **Arguments: ** The only argument passed to `initExp` is the
  arguments dictionary that the user sends to the API endpoint.  In
  particular, they conform to the input specification in the YAML.
  They are passed in as a single `args` dictionary which is the
  function's only argument.

* **Typical behaviour: ** `initExp` is expected to, at a minimum, save
  the experiment's targets as well as any experiment-specific
  parameters (as opposed to algorithm-specific parameters, which are
  saved by each algorithm's `initExp` functions)

* **Return values: ** `initExp` is expected to return two values:

  * The possibly modified arguments dictionary, which will be saved in the
  collection `butler.experiment`
  
  * A dictionary of arguments that will be passed on to each of the
  algorithms' `initExp` functions in turn as keyword arguments.

### `getQuery`: 

The application-level `getQuery` function is called **after** an
algorithm has been selected to handle the query and that algorithm's
`getQuery` function has been called.

* **Arguments: ** The arguments passed to `getQuery` are both the
  original query request that the user sent to the API endpoint, as
  well as the query response that the algorithm provided.  

* **Typical behaviour: ** Often, the algorithm will supply in terms of
  an index, as if to say "we should ask a question about the 7th
  object", say.  `getQuery` is responsible for translating this into
  the data needed to actually display the query, such as getting the
  URL for the 7th target image, and collecting the possible labels
  that we want to ask about.

* **Return values: ** `getQuery` returns only one value:

  * A dictionary containing all the information needed to display the
  query to an experiment participant.  This gets augmented with
  metadata about the query (its uid, participant uid, experiment uid,
  etc.), stored in `butler.queries`, and passed on to the user
  (possibly via a widget if requested--see the next section).

### `processAnswer`:

The application-level `processAnswer` function is called **before**
the answer is passed to the appropriate algorithm.

* **Arguments: ** The arguments passed to `processAnswer` are both the
  original stored query from `butler.queries` that the participant is
  responding to, as well as the dictionary of arguments comprising
  their response (conforming to the YAML specification for
  `processAnswer`).

* **Typical behaviour: ** The job of `processAnswer` is to take the
    answer in whatever form it was provided (e.g. the label that the
    user clicked on) and translate this into something that the
    algorithm's `processAnswer` function is expecting (e.g. the index
    of that label in the list of labels).  

* **Return values: ** `processAnswer` is expected to return two values:

  * A dictionary describing the answer to the query, which will be
    added to the query entry in `butler.queries`.
  
  * A dictionary of arguments that will be passed on to the
    appropriate algorithm's `processAnswer` function as keyword
    arguments.
  
### `getModel`: 

The application-level `getModel` function is called **after** the
algorithm's `getModel` function has been called.

* **Arguments: ** The arguments passed to `getModel` are both the
  original request that the user sent to the API endpoint, as well as
  the model response that the algorithm provided.

* **Typical behaviour: ** If algorithms may return slightly different
  types of models and it is desired that the model output be uniform
  across algorithms, this is the place to do the computation to make
  it so.  Otherwise, this function may simply package the algorithm
  response into a dictionary and return it.

* **Return values: ** `getModel` returns only one value:

  * A dictionary containing all the information needed to display the
  model to an experimenter (either as a string or on a dashboard--see
  section 1.5).  


We now go through the implementation of each of these functions in turn: 

### `initExp`: 

``` python
    def initExp(self, butler, args):
        # Save the target set
        if 'targetset' in args['args']['targets'].keys():
            n  = len(args['args']['targets']['targetset'])
            self.TargetManager.set_targetset(exp_uid, args['args']['targets']['targetset'])

            # Compute the number of targets and dimension of features
            # from the targetset and save them as well
	    
            d = len(args['args']['targets']['targetset'][0]['meta']['features'])
            args['args']['n'] = n
            args['args']['d'] = d
            del args['args']['targets']

        # Algorithm initExp functions need only n as an argument, 
        alg_args = {'n':args['args']['n']}
	
        return args,alg_args
```

### `getQuery`: 

``` python
    def getQuery(self, butler, query_request, alg_response):
        # Get the information about the target they want
        target  = self.TargetManager.get_target_item(exp_uid, alg_response)
	
	# Don't pass on the feature vector information, since this is probably large
        del target['meta']
	
        return {'target':target,'labels':butler.experiment.get(key='labels')}
```

### `processAnswer`:

``` python
    def processAnswer(self, butler, query, answer):
        target = query['target']
        target_label = answer['args']['target_label']
     
        # Log the model for each algorithm every ~25 queries
        num_reported_answers = butler.experiment.increment(key='num_reported_answers_for_' + query['alg_label'])
        if (num_reported_answers + 1) % 25 == 0:
            butler.job('getModel', json.dumps({'exp_uid':exp_uid,'args':{'alg_label':query['alg_label'], 'logging':True}}))

        algs_args_dict = {'target_index':target['target_id'],'target_label':target_label}
        query_update = {'target_index':target['target_id'],'target_label':target_label}
        return query_update,algs_args_dict
```

### `getModel`:

``` python
    def getModel(self, butler, args, alg_response):
        return alg_response
```