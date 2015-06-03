This goal of this document is to define and discuss the key resources and endpoints for the NEXT system API. 

We have generally followed RESTful API development guidelines, so NEXT serves queries using a stateless API that implements the basic HTTP request types (e.g. `GET` and `POST`) for most resources. All data payloads in NEXT  should utilize standard `JSON` encoding. 

### Experiments

The Experiment resource is used to initialize new experiments, and to obtain all experiment parameters and settings for reference. Once created, experiments are assigned a unique identifier `exp_uid` and an access key `exp_key`. These two data objects are used in most resource endpoints, as they tie together all experiment data within the NEXT system database.  

Methods:
  - `GET`: Get the all experiment parameters for a given 

      endpoint: `http://my_ec2_DNS:8000/experiment/<string:exp_uid>/<string:exp_key>`

  - `POST`: Create a new experiment

      endpoint: `http://my_ec2_DNS:8000/experiment`

### getQuery

### reportAnswer

### Stats

### Predict

### Logs

### Participants

### Targets

### Widgets

### WidgetKeys