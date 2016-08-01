## Step 2: Write an interface

~~Now that we have the algorithms written, there are a few steps between the barebones algorithm code and the NEXT REST API that allows a participant to request a query in a browser and get back an HTML page with the query displayed.  The two main steps are:~~
* We need to define what that request for a query has to look
  like--the **interface**
* We need code that takes the data out of that request and calls the
  algorithm code--the **application code**.

******************************************************************************************

1. explain how yaml corresponds to json
2. go through each function (be careful on getQuery)
3. Segue - application code gets the args of these dictionaries


This section of the tutorial will discuss the interface specification for an application following the one given in `PoolBasedClassification.yaml`. 

Since many of the inputs are common across all applications, a common set of inputs is described in `next/apps/base.yaml` (whose contents are also described [here](https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Required-Inputs)). This file should not be changed. All interface files are in a standard YAML format, described [here](https://github.com/daniel3735928559/pijemont#api-dictionary-format).

`PoolBasedClassification.yaml` contains the application-specific inputs that are merged with the inputs contained in `base.yaml` to define the specification for each function:

```yaml
extends: [base.yaml]

initExp:
  args:
    args:
      description: Application specific arguments for initExp
      type: dict
      values:
        d:
          description: Feature dimension.
          type: num
        alg_list:
          values:
            values:
              test_alg_label:
                description: Which algorithm to test against.
                type: str
        targets:
          description: Experiment targets
          values:
            targetset:
              description: A target set.
              type: list
              values: 
                type: dict
                values:
                  primary_description:
                    type: str
                    description: The description of the target
                  alt_description: 
                    type: str
                    description: The description of the target
                  primary_type:
                    type: str
                    description: The type of target
                    values: ["text","image"]
                  alt_type: 
                    type: str
                    description: The description of the target
                    values: ["text","image"]
                  features:
                    type: list
                    description: Feature vector for this target
                    values: 
                      type: num

processAnswer:
  args:
    args:
      description: Arguments for initExp
      type: dict
      values:
        target_label:
          description: The label in {-1,1} provided by participant of the target.
          type: num

getModel:
  args:
    args:
      values:
        logging:
          description: whether you want this logged in app_id:APP-EVALUATION
          type: boolean
          default: false
```



Let's go through these in more detail.

* `initExp`: Translated to a JSON object, the following will be posted to a server running NEXT:
```json
{
    "app_id": "PoolBasedBinaryClassification",
    "args": {
        "instructions": "Example instructions",
        "debrief": "Example debrief", 
        "d": 2,
        "alg_list": [
            {
                "alg_label": "Test", 
                "alg_id": "RandomSamplingLinearLeastSquares", 
                "test_alg_label": "Test"
            }, 
            {
                "alg_label": "RandomSamplingLinearLeastSquares", 
                "alg_id": "RandomSamplingLinearLeastSquares", 
                "test_alg_label": "Test"
            }
        ],
        "algorithm_management_settings": {
            "params": [
                {
                    "alg_label": "Test", 
                    "proportion": 0.2
                }, 
                {
                    "alg_label": "RandomSamplingLinearLeastSquares", 
                    "proportion": 0.8
                }
            ], 
            "mode": "fixed_proportions"
        },  
        "participant_to_algorithm_management": "one_to_many",         
        "targets": {
            "targetset": [
                {
                    "meta": {"features": [-2.539, -0.816]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "0", 
                    "alt_description": "0"
                }, 
                {
                    "meta": {"features": [0.0817, -0.441]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "1", 
                    "alt_description": "1"
                }, 
                {
                    "meta": {"features": [1.732, -1.882]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "2", 
                    "alt_description": "2"
                }, 
                {
                    "meta": {"features":[1.0472, -0.0269]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "3", 
                    "alt_description": "3"
                }, 
                {
                    "meta": {"features": [-0.39692393718294133, 1.1599476516645877]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "4", 
                    "alt_description": "4"
                }
            ]
        }, 
        "failure_probability": 0.01, 
    }, 
}
```

Let us now see how we arrived at this as the input that will initialize the experiment by looking at the YAML specification for `initExp`.  For example, the need for `app_id` is specified in [base.yaml lines 4-6](https://github.com/nextml/NEXT/blob/master/next/apps/base.yaml#L4-L6).  Here, we find the requirement that this value be a string (line 6) and it is mentioned (line 5) that this is the ID (i.e. the name) of the application (so, in our case, "PoolBasedBinaryClassification").  

Likewise, 

* `getQuery` needs:
  * `participant_uid`: A string identifying the participant

* `processAnswer` needs:
  * `query_uid`: A string uniquely identifying the query that was asked
  * `label`: A string saying which label was selected

* `getModel` needs:
  * Nothing at all!

In addition, there are required arguments necessitated by NEXT for
each of these, as documented [here](NEXT-Reference:-Required-Inputs).


In our case, this looks like:

