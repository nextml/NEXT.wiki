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
 
### The REST API

### The dashboard API

### The query page API

### The assistant