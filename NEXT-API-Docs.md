This goal of this document is to define and discuss the key resources and endpoints for the NEXT system API.

### Some preliminaries
- We have generally followed [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) API development guidelines, so NEXT serves queries using a stateless API that implements the basic HTTP request types (e.g. `GET` and/or `POST`) for as necessary API resources. 
- All data payloads in NEXT  should utilize standard `JSON` encoding. 
- The required `POST` arguments for some resources are *highly* application specific, so users should consult the `learningLibrary` for specific usage details.
- The API blueprint is laid out in [api_blueprint.py](https://github.com/nextml/NEXT/blob/master/next/api/api_blueprint.py).

### Experiments

The `Experiment` resource is used to initialize new experiments, and to obtain all experiment parameters and settings for reference. Once created, experiments are assigned a unique identifier `exp_uid` and an access key `exp_key`. These two data objects are used in most resource endpoints, as they tie together all experiment data within the NEXT system database.  

  - `GET`: Get the all experiment parameters for a given 

      endpoint: `http://my_ec2_DNS:8000/api/experiment/[string:exp_uid]/[string:exp_key]`

  - `POST`: Create a new experiment

      endpoint: `http://my_ec2_DNS:8000/api/experiment`

### getQuery

The `getQuery` resource implements a RESTful interface for serving active queries.

  - `POST`: Request an adaptive query

      endpoint:  `http://my_ec2_DNS:8000/api/experiment/getQuery`

### processAnswer

The `processAnswer` resource facilitates the answering or labeling of a query.

  - `POST`: Report the answer to a `getQuery` for processing and `modelUpdate`

      endpoint: `http://my_ec2_DNS:8000/api/experiment/processAnswer`


### stats

  - `POST`: Request various statistics or plots computed on experiment data

      endpoint: `http://my_ec2_DNS:8000/api/experiment/stats`

### predict

  - `POST`: Request predictions for the given objects of interest

      endpoint: `http://my_ec2_DNS:8000/api/experiment/predict`

### About

endpoint: `http://my_ec2_DNS:8000/api/about`

### Logs

  - `GET`: Request all system and participant data logs for a given experiment. Accepts an additional query string key, 'zip'. If true, a zip file of the data is returned.

      endpoint: `http://my_ec2_DNS:8000/api/experiment/[string:exp_uid]/[string:exp_key]/logs`

### Participants

  - `GET`: Request all system and participant data logs for a given experiment. Accepts an additional query string key, 'zip'. If true, a zip file of the data is returned.

      endpoint: `http://my_ec2_DNS:8000/api/experiment/[string:exp_uid]/[string:exp_key]/participants?zip=True`

### Targets

In NEXT jargon, `Targets` refer to the particular data objects studied in a given experiment. Targets may be text, images, or a combination of both. Note that the NEXT API does not store image data directly; rather, we relay on external hosting and store live URLs for targets.

  - `GET`: Get the all target URLs and metadata for a given experiment 

      endpoint: `http://my_ec2_DNS:8000/api/targets/[string:exp_uid]/[string:exp_key]`

  - `POST`: Create a new target mapping

      endpoint: `http://my_ec2_DNS:8000/api/targets/createtargetmapping`

### Widgets

`Widgets` are nicely styled code-on-demand elements that can reduce the amount of work needed to run an experiment. Currently implemented Widgets include various dashboard plots and query_page elements.

  - `POST`: request a widget

      endpoint: `http://my_ec2_DNS:8000/api/widgets/getwidget`

//### WidgetKeys

//  - `POST`: request temporary widget access keys

//     endpoint: `http://my_ec2_DNS:8000/api/temp-widget-keys`