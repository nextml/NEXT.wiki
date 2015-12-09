###`initExp(args, app_id)`

Dictionary for initialization of experiment.

####Arguments:

* `args` = Dictionary with the following keys:
   * `participant_to_algorithm_management`:`"one-to-one" | "one-to-many"`  
       How particpants are routed to algorithms.
   * `alg_list`:List, all of whose elements are as follows:  
        * Dictionary with the following keys:
            * `alg_label`:`string`  
                A name for this algorithm of your choosing.
            * `alg_id`:`"CrowdKernel" | "UncertaintySampling" | "STE" | "RandomSampling"`  
                A supported algorithm type in the system.
            * `test_alg_label`:`string`  
                Which algorithm to test against.
            
  
       A list of algorithms you plan to use in this experiment.
   * `algorithm_management_settings`:Dictionary with the following keys:
      * `params`:Dictionary with the following keys:
         * `proportions`:List, all of whose elements are as follows:  
              * Dictionary with the following keys:
                  * `alg_label`:`string`  
                      An alg label, matching one of the ones declared in alg_list.
                  * `proportion`:`num`  
                      Proportion of queries to give to this algorithm.
                  
  
             List of proportions per app type.
           
          
      * `mode`:`"fixed_proportions"`  
          
        
       
   * `d`:`num`  
       Dimension of embedding.
   * `n`:`num`  
       Number of items.
   
* `app_id` = `"PoolBasedTripletMDS"`

###`getQuery(exp_uid, exp_key, args)`

[optional] A request to determine which query to pose to the user

####Arguments:

* `exp_uid` = `string`
* `exp_key` = `string`
* `args` = Dictionary with the following keys:
   * `participant_uid`:`string`  
       unique identifier of session for
                                a participant answering questions, if key
                                non-existant particpant_uid is assigned as exp_uid.
   

###`processAnswer(exp_uid, exp_key, args)`

Report back the reward of pulling the arm suggested by getQuery

####Arguments:

* `exp_uid` = `string`
* `exp_key` = `string`
* `args` = Dictionary with the following keys:
   * `query_uid`:`string`  
       Unique identifier of query
   
