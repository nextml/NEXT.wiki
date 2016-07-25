## Step 2: Write an interface

Now that we have the algorithms written, there are a few steps between
the barebones algorithm code and the NEXT REST API that allows a
participant to request a query in a browser and get back an HTML page
with the query displayed.  The two main steps are:

* We need to define what that request for a query has to look
  like--the **interface**

* We need code that takes the data out of that request and calls the
  algorithm code--the **application code**.

This section of the tutorial will discuss the interface specification.

We can start by enumerating the data that each function needs:

* `initExp` needs:
  * `labels`: the list of labels (each of which is a string)
  * `targets` the list of targets, each of which should look like `{'url':image_url, 'meta':{'features':[...]}}`

  (Note that the number `n` of targets can be deduced from `targets`.)
  
* `getQuery` needs:
  * `participant_uid`: A string identifying the participant

* `processAnswer` needs:
  * `query_uid`: A string uniquely identifying the query that was asked
  * `label`: A string saying which label was selected

* `getModel` needs:
  * Nothing at all!

In addition, there are required arguments necessitated by NEXT for
each of these, as documented [here](NEXT-Reference:-Required-Inputs).

These are all combined into a interface descriptor file in YAML
format, as described
[here](https://github.com/daniel3735928559/pijemont#api-dictionary-format).

In our case, this looks like:

``` yaml
initExp:
  description: Dictionary for initialization of experiment.
  type: dict
  values:
    app_id:
      description: PoolBasedBinaryClassification
      type: str
      values: [PoolBasedBinaryClassification]
    args:
      description: Arguments for initExp
      type: dict
      values:
        alg_list:
          description: A list of algorithms you plan to use in this experiment.
          type: list
          values:
            type: dict
            description: An entry for each algorithm
            values:
              alg_id:
                description: A supported algorithm type in the system.
                type: str
                values: [RandomSamplingLinearLeastSquares]
              alg_label:
                description: A name for this algorithm of your choosing.
                type: str
              test_alg_label:
                description: Which algorithm to test against.
                type: str

        instructions:
          description: The instructions the particpant will see when experiment first launched.
          type: str
          default: Please select the label that is most appropriate
          optional: true

        debrief:
          description: The message that the participant will see when done with the experiment.
          type: str
          default: Thank you for participating
          optional: true


        algorithm_management_settings:
          description: How individual algorithms are selected.
          type: dict
          values:
            mode:
              description: Currently, 'fixed_proportions' is the only implement mode and a probability of an algorithm being drawn has to be selected.
              type: str
              values: [fixed_proportions]
            params:
              description: (note; documentation for 'mode=fixed_proportions'). Parameters to help select an algorithm.
              type: list
              values:
                description: List of proportions per app type. Note; must be positive and the sum of 'proportions' must add up to 1.
                type: dict
                values:
                  alg_label:
                    description: An alg label, matching one of the ones declared in alg_list.
                    type: str
                  proportion:
                    description: Proportion of queries to give to this algorithm.
                    type: num
        num_tries:
          description: The number of queries the participant will answer.
          type: num
          default: 25
          optional: true
        participant_to_algorithm_management:
          description: How many algorithms does one participant see? (i.e., "one-to-many" means one participant sees many different algorithms).
          type: str
          values: [one_to_one, one_to_many]

        labels
	  description: The labels
	  type: list
	  values:
	    type:string
        targets:
          description: A target set.
          type: list
          values:
	    description: An individual target
	    type: dict
	    values:
	      url:
	        description: the location of the image
	        type: string
              meta:
	        description: Any metadata about this target
		type: dict
		values:
		  features:
		    type:list
		    values:
		      type:num

getQuery:
  description: 'Is this target label 0 or 1?'
  type: dict
  values:
    exp_uid:
      description: The experiment unique identifier.
      type: str

    args:
      description: Arguments for initExp
      type: dict
      values:
        participant_uid:
          description: unique identifier of session for a participant answering questions, if key non-existant particpant_uid is assigned as exp_uid.
          type: str
          optional: true
        widget:
          description: whether to send widget html or json response
          type: boolean
          default: false
          
processAnswer:
  description: reporting back the label of the target given by getQuery
  type: dict
  values:
    exp_uid:
      description: The experiment unique identifier.
      type: str
    args:
      description: Arguments for initExp
      type: dict
      values:
        label:
          description: The label in {-1,1} provided by participant of the target.
          type: num
        query_uid:
          description: The unique identifier for the query.
          type: str
        response_time:
          description: The time taken for the participant to answer the query.
          type: num
        timestamp_answer_received:
          description: The time the answer was recieved. Added by the NEXT Broker and should not be inputted by user.
          type: str
          
getModel:
  description: Make a prediction from a specific alg
  type: dict
  values:
    exp_uid:
      description: The experiment unique identifier.
      type: str
    args:
      description: getModel args.
      type: dict
      values: 
        alg_label:
          description: alg_label of algorithm making the call
          type: str
        logging:
          description: whether you want this logged in app_id:APP-EVALUATION
          type: boolean
          default: false
```