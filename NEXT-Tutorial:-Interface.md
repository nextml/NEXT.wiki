## Step 2: Write an interface

1. explain how yaml corresponds to json, getQuery, processAnswer
2. go through each function (be careful on getQuery)
3. Segue - application code gets the args of these dictionaries


This section of the tutorial will discuss the interface specification for an application following the one given in `PoolBasedClassification.yaml`. 

Since many of the inputs are common across all applications, a common set of inputs is described in `next/apps/base.yaml` (whose contents are also described [here](https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Required-Inputs) and should not be changed!). All interface files are in a standard YAML format, described [here](https://github.com/daniel3735928559/pijemont#api-dictionary-format).

`PoolBasedClassification.yaml` contains the application-specific inputs that are merged/inherited with the inputs contained in `base.yaml` to define the specification for each function:
```yaml
extends: [base.yaml]
initExp:
  args:
    args:
      values:
        alg_list:
          values:
            values:
              alg_id:
                description: Supported algorithm types for PoolBasedTripletMDS.
                values: [RandomSamplingLinearLeastSquares]
              test_alg_label:
                description: alg_label of the algorithm whose collected labels to use as a test set when validating this algorithm. A resulting plot of test-error on points is available on the dashboard.
                type: str
        targets:
          values:
            targetset:      
              values: 
                values:
                  meta:
                    type: dict
                    values:
                      features: 
                        description: A feature vector for this item. 
                        type: list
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
```



Let's go through these in more detail.

* `initExp`: Translated to a JSON object, the following is an example of what will be posted to a server running NEXT:
```json
{
    "app_id": "PoolBasedBinaryClassification",
    "args": {
        "instructions": "Example instructions",
        "debrief": "Example debrief", 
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
                    "primary_description": "Target 0", 
                    "alt_description": "0"
                }, 
                {
                    "meta": {"features": [0.0817, -0.441]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "Target 1", 
                    "alt_description": "1"
                }, 
                {
                    "meta": {"features": [1.732, -1.882]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "Target 2", 
                    "alt_description": "2"
                }, 
                {
                    "meta": {"features":[1.0472, -0.0269]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "Target 3", 
                    "alt_description": "3"
                }, 
                {
                    "meta": {"features": [-0.396, 1.159]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "Target 4", 
                    "alt_description": "4"
                },
				...
            ]
        },
    }, 
}
```

Let us now see how we arrived at this as the input that will initialize the experiment by looking at the YAML specification for `initExp`.  For example, the need for `app_id` is specified in [base.yaml lines 4-6](https://github.com/nextml/NEXT/blob/master/next/apps/base.yaml#L4-L6).  Here, we find the requirement that this value is a string (line 6) and it is mentioned (line 5) that this is the ID (i.e. the name) of the application (so, in our case, "PoolBasedBinaryClassification"). In a similar way, the `meta` key in each target is explicitly specified in `targets`.

[comment]: <> (INSERT EXAMPLE RESPONSE FROM NEXT)


* `getQuery`: `getQuery` is not explicitly specified in the yaml in api calls are not explicitly specified here (there is no application specific information) and so will be inherited from `base.yaml`. An example post:

And an example response:

This response will be discussed in more detail later, for now it suffices to note that it consists of:


* `processAnswer`: The `processAnswer` interface requires a `query_id` and a label for the item given in this query. Example JSON input:

Example response:


* `getModel`: We will discuss `getModel` when we talk more about dashboards.

In addition, there are required arguments necessitated by NEXT for
each of these, as documented [here](NEXT-Reference:-Required-Inputs).


In our case, this looks like:

