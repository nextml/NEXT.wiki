###`processAnswer(args, exp_uid)`

reporting back the reward of pulling the arm suggested by getQuery

####Arguments:

* `args` = Dictionary with the following keys:
   * `target_winner`:`num`  
       The ID of the target that won the given query.
   * `response_time`:`num`  
       The time taken for the participant to answer the query.
   * `query_uid`:`string`  
       The unique identifier for the query.
   * `timestamp_answer_received`:`string`  
       The time the answer was recieved. Added by the NEXT Broker and should not be inputted by user.
   
* `exp_uid` = `string`

###`getQuery(args, exp_uid)`

A request to ask the query: "is {center} more similar to {left} or {right}?"

####Arguments:

* `args` = Dictionary with the following keys:
   * `participant_uid`:`string`  
       unique identifier of session for a participant answering questions, if key non-existant particpant_uid is assigned as exp_uid.
   * `widget`:`boolean`  
       whether to send widget html or json response
   
* `exp_uid` = `string`

###`getModel(args, exp_uid)`

Make a prediction from a specific alg

####Arguments:

* `args` = Dictionary with the following keys:
   * `logging`:`boolean`  
       whether you want this logged in app_id:APP-EVALUATION
   * `alg_label`:`string`  
       alg_label of algorithm making the call
   
* `exp_uid` = `string`

###`initExp(app_id, args)`

Dictionary for initialization of experiment.

####Arguments:

* `app_id` = `"PoolBasedTripletMDS"`
* `args` = Dictionary with the following keys:
   * `d`:`num`  
       Dimension of embedding.
   * `participant_to_algorithm_management`:`"one_to_one" | "one_to_many"`  
       How many algorithms does one participant see? (i.e., "one-to-many" means one participant sees many different algorithms).
   * `num_tries`:`num`  
       The number of queries the participant will answer.
   * `algorithm_management_settings`:Dictionary with the following keys:
      * `mode`:`"fixed_proportions"`  
          Currently, 'fixed_proportions' is the only implement mode and a probability of an algorithm being drawn has to be selected.
      * `params`:List, all of whose elements are as follows:  
           * Dictionary with the following keys:
               * `proportion`:`num`  
                   Proportion of queries to give to this algorithm.
               * `alg_label`:`string`  
                   An alg label, matching one of the ones declared in alg_list.
               
  
          (note; documentation for 'mode=fixed_proportions'). Parameters to help select an algorithm.
        
       How individual algorithms are selected.
   * `failure_probability`:`num`  
       Confidence of result.
   * `debrief`:`string`  
       The message that the participant will see when done with the experiment.
   * `instructions`:`string`  
       The instructions the particpant will see when experiment first launched.
   * `targets`:`num` | `targetset`  
       targets
   * `alg_list`:List, all of whose elements are as follows:  
        * Dictionary with the following keys:
            * `alg_label`:`string`  
                A name for this algorithm of your choosing.
            * `test_alg_label`:`string`  
                Which algorithm to test against.
            * `alg_id`:`"CrowdKernel" | "RandomSampling" | "STE" | "UncertaintySampling"`  
                A supported algorithm type in the system.
            
  
       A list of algorithms you plan to use in this experiment.
   

###`getStats(args, exp_uid)`

getStats yeahhhh!

####Arguments:

* `args` = Dictionary with the following keys:
   * `stat_id`:`string`  
       stat_id
   * `params`:Dictionary with the following keys:
      * `alg_label`:`string`  
          alg_label
      * `task`:`string`  
          task
        
       params
   
* `exp_uid` = `string`
