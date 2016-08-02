## The NEXT API

Once you have a machine running with NEXT, then its functions are
exposed through a web API, available on port 8000 of that machine.
For example, if the machine running NEXT has IP 1.2.3.4, then a GET
request to `1.2.3.4:8000/dashboard/experiment_list` will return all
the currently running experiments.

Here, we explain all the functions available in this API and how to
call them.  They are divided into four basic types:

* `/api/` is the root path of the NEXT **REST API** can be accessed, which
  is used for starting and interacting with experiments.

* `/dashboard/...` is the root path for the **dashboard API**, by
  which you can access information about currently running
  experiments.

* `/query/...` is the root path for the **query page API**, which is
  how you can access HTML pages that show you queries for the various
  currently running experiments.

* `/assistant/...` is the root path for the **assistant** which
  provides easy access to documentation on how to call the various
  applications.

Some of the API endpoints require POST requests.  The arguments for
these (unless otherwise specified) should be given as JSON strings.
Endpoints that require GET requests take their arguments (where
applicable) as part of the URL.  These arguments will always be
denoted with angle brackets as part of the path, as in `GET
/api/experiment/<exp_uid>`.
 
### The REST API

* `POST /api/experiment`: Initializes an experiment with the supplied
  parameters.

  **Arguments:**
  
  * `app_id`: The name of an application in NEXT
  (e.g. PoolBasedBinaryClassification)
  
  * `args`: The arguments for the specified application's `initExp`
    function.  The particular application will specify the format of
    this argument.

* `POST /api/experiment/getQuery`: Gets a query from a currently
  running experiment.

  **Arguments:**

  * `exp_uid`: The UID of the experiment for which you wish to get a
    query.

  * `args`: The arguments for the `getQuery` function of the
    application that is being used for the experiment.  The
    application will specify the format of this argument.

* `POST /api/experiment/processAnswer`: Returns an answer to a query
  that was asked as part of a currently running experiment.

  **Arguments:**

  * `exp_uid`: The UID of the experiment for which you are answering a
    query.

  * `args`: The arguments for the `processAnswer` function of the
    application that is being used for the experiment.  The
    application will specify the format of this argument.

* `POST /api/experiment/getModel`: Gets the current model generated
  from the already-answered queries in a particular experiment.

  **Arguments:**

  * `exp_uid`: The UID of the experiment for which you wish to get the
    model.

  * `args`: The arguments for the `getModel` function of the
    application that is being used for the experiment.  The
    application will specify the format of this argument.

* `GET /api/experiment/<exp_uid>`: Returns (in JSON format) the arguments with which
  the experiment whose UID is `exp_uid` was initialized.

* `GET /api/experiment/<exp_uid>/logs`: Returns (in JSON format) all
  the logged data associated with the experiment whose UID is
  `exp_uid`.
  
* `GET /api/experiment/<exp_uid>/logs/<log_type>`: Returns (in JSON
  format) all the logged data of type `log_type` associated with the
  experiment whose UID is `exp_uid`.

* `GET /api/experiment/<exp_uid>/participants`: Returns (in JSON
  format) data about all the participants in the experiment with UID
  `exp_uid`.

* `GET /api/database/databasebackup`: Download a zip file of the
  entire database for the instance of NEXT.

* `POST /api/database/databaserestore`: This POST request requires a
  file upload, with the file named primary_file being a zip file.  It
  will restore the entire database for the instance of NEXT to the
  state in the supplied zip file.  

### The dashboard API

* `GET /dashboard/experiment_list`: 

* `GET /dashboard/get_stats`: 

* `GET /dashboard/system_monitor`: 

* `GET /dashboard/experiment_dashboard/<exp_uid>/<app_id>`: 

### The query page API

* `GET /query/query_page/<page>/<exp_uid>`: 

### The assistant

* `GET /assistant/doc/<app_id>/<format>`: 