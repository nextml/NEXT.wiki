## Step 2: Write an interface

~~Now that we have the algorithms written, there are a few steps between the barebones algorithm code and the NEXT REST API that allows a participant to request a query in a browser and get back an HTML page with the query displayed.  The two main steps are:~~
* We need to define what that request for a query has to look
  like--the **interface**
* We need code that takes the data out of that request and calls the
  algorithm code--the **application code**.

******************************************************************************************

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
        failure_probability:
          description: Confidence of result.
          type: num
        alg_list:
          values:
            values:
              test_alg_label:
                description: Which algorithm to test against.
                type: str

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
    "app_id": "PoolBasedBinaryClassification"
    "args": {
        "instructions": "You want instructions, here are your test instructions"
        "debrief": "You want a debrief, here is your test debrief", 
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
                    "meta": {"features": [-2.5395638631010962, -0.81630235725530886]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "[-2.5395638631010962, -0.81630235725530886]", 
                    "alt_description": "0"
                }, 
                {
                    "meta": {"features": [0.081765712519981631, -0.44124813571676558]}, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "[0.081765712519981631, -0.44124813571676558]", 
                    "alt_description": "1"
                }, 
                {
                    "meta": {
                        "features": [
                            1.732757193949362, 
                            -1.882925436497801
                        ]
                    }, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "[1.732757193949362, -1.882925436497801]", 
                    "alt_description": "2"
                }, 
                {
                    "meta": {
                        "features": [
                            1.0472513721693766, 
                            -0.0269086437416216
                        ]
                    }, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "[1.0472513721693766, -0.0269086437416216]", 
                    "alt_description": "3"
                }, 
                {
                    "meta": {
                        "features": [
                            -0.39692393718294133, 
                            1.1599476516645877
                        ]
                    }, 
                    "alt_type": "text", 
                    "primary_type": "text", 
                    "primary_description": "[-0.39692393718294133, 1.1599476516645877]", 
                    "alt_description": "4"
                }
            ]
        }, 
        "failure_probability": 0.01, 
    }, 
}
```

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


In our case, this looks like:

