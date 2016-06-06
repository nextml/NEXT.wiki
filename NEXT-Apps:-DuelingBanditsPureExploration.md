###`initExp(args, app_id)`

Dictionary for initialization of experiment.

####Arguments:

* `args` = Dictionary with the following keys:
   * `context`:`string`  
       The URL of the image/video or text of the context.
   * `participant_to_algorithm_management`:`"one_to_one" | "one_to_many"`  
       How many algorithms does one participant see? (i.e., "one-to-many" means one participant sees many different algorithms).
   * `failure_probability`:`num`  
       Confidence of result.
   * `num_tries`:`num`  
       The number of queries the participant will answer.
   * `algorithm_management_settings`:Dictionary with the following keys:
      * `mode`:`"fixed_proportions"`  
          Currently, 'fixed_proportions' is the only implement mode and a probability of an algorithm being drawn has to be selected.
      * `params`:List, all of whose elements are as follows:  
           * Dictionary with the following keys:
               * `alg_label`:`string`  
                   An alg label, matching one of the ones declared in alg_list.
               * `proportion`:`num`  
                   Proportion of queries to give to this algorithm.
               
  
          (note; documentation for 'mode=fixed_proportions'). Parameters to help select an algorithm.
        
       How individual algorithms are selected.
   * `instructions`:`string`  
       The instructions the particpant will see when experiment first launched.
   * `alg_list`:List, all of whose elements are as follows:  
        * Dictionary with the following keys:
            * `alg_label`:`string`  
                A name for this algorithm of your choosing.
            * `alg_id`:`"BR_LilUCB" | "BR_Random"`  
                A supported algorithm type in the system.
            
  
       A list of algorithms you plan to use in this experiment.
   * `context_type`:`"image" | "text" | "video"`  
       What type of content will the participant see every query? An image, video or text?
   * `targets`:`num` | `targetset`  
       targets
   * `debrief`:`string`  
       The message that the participant will see when done with the experiment.
   
* `app_id` = `"DuelingBanditsPureExploration"`

###`processAnswer(exp_uid, args)`

reporting back the reward of pulling the arm suggested by getQuery

####Arguments:

* `exp_uid` = `string`
* `args` = Dictionary with the following keys:
   * `target_winner`:`num`  
       The ID of the target that won the given query.
   * `timestamp_answer_received`:`string`  
       The time the answer was recieved. Added by the NEXT Broker and should not be inputted by user.
   * `query_uid`:`string`  
       The unique identifier for the query.
   * `response_time`:`num`  
       The time taken for the participant to answer the query.
   

###`getQuery(exp_uid, args)`

A request to ask the query: "which do you prefer? The {left} or {right}?

####Arguments:

* `exp_uid` = `string`
* `args` = Dictionary with the following keys:
   * `widget`:`boolean`  
       whether to send widget html or json response
   * `participant_uid`:`string`  
       unique identifier of session for a participant answering questions, if key non-existant particpant_uid is assigned as exp_uid.
   

###`getStats(exp_uid, args)`

The dashboard displays these stats along with the defaults.

####Arguments:

* `exp_uid` = `string`
* `args` = Dictionary with the following keys:
   * `stat_id`:`string`  
       Which function to call? This function is found in the file ./dashboard/dashboard.py.
   * `params`:Dictionary with the following keys:
      * `alg_label`:`string`  
          Which algorithm are these stats for?
      * `task`:`string`  
          Stats for this process (e.g., getQuery) are obtained
        
       params
   

###`getModel(exp_uid, args)`

Make a prediction from a specific alg

####Arguments:

* `exp_uid` = `string`
* `args` = Dictionary with the following keys:
   * `alg_label`:`string`  
       alg_label of algorithm making the call
   * `logging`:`boolean`  
       whether you want this logged in app_id:APP-EVALUATION
   
