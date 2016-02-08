A butler object gets passed to all application and algorithm functions to provide the following capabilities:

* Access to stored data
* Make calls to other algorithm and application functions, either synchronously or asynchronously.

### Access to stored data--Theory

Stored data is divided into collections, each of which stores dictionaries.  Each dictionary has a unique id that can be used to access it, and certain default behaviour: 

#### `experiment`

Where the information about the currently running experiment is stored (for example, the information passed in when the experiment is initialised)

*Default behaviours:* 

* When `MyApp.initExp` is called, the value it returns is stored in this collection.

#### `algorithms`

Information about the various algorithms being tested in a given experiment (for instance, the type of each algorithm)

*Default behaviours:*

* When `MyApp.initExp` is called, it returns a dictionary describing the experiment, including information about the algorithms involved.  If this dictionary is called `exp_dict`, then it is assumed that `exp_dict.args.alg_list` contains a list of dictionaries describing the algorithms.  These are stored in the `algorithms` collection when `MyApp.initExp` returns.

#### `queries`

The `queries` collection contains information about each query that has been sent out in response to a `getQuery` call.  

*Default behaviours:* 

* Every time MyApp.getQuery is called, its return value is stored into the queries collection under a unique ID called `query_uid`.  
* Every time MyApp.processAnswer is called, its return value is a dictionary whose `query_update` key contains a dictionary whose entries are added to the query dictionary for the corresponding query_uid.

#### `participants`

Information about participants, such as how many answers each participant has provided.  

*Default behaviours:* 

* If a getQuery call is made with a participant_uid that has not been seen before, an entry in this collection is created for that participant and they are assigned an algorithm that will be used to supply them with queries according to the experiment specification.
* Every time MyApp.processAnswer is called, the participant providing the answer has their `num_reported_answers` value incremented.

#### `other`

This collection is for anything else that needs storing.  It is not used in the default setup at 

### Access to stored data--Practice

Each collection can be accessed from app and algorithm functions as `butler.experiment`, `butler.queries`, etc.  They all have the following functions: 

* `get(uid, key, pattern)`
  Get an object from the collection (possibly by pattern), or an entry (or entries) from an object in the collection.
  * key == None and pattern == None:                         return collection[uid]
  * key != None and pattern == None and type(key) != list:   return collection[uid][key]
  * key != None and pattern == None and type(key) == list:   return [collection[uid][k] for k in key]
  * pattern != None:                                         return collection[uid] matching pattern
* `set(uid, key, value)`
  Set an object in the collection, or an entry in an object in the collection.
  * key == None:    collection[uid] = value
  * key != None:    collection[uid][key] = value
* `exists(uid)`
  Check if an object with the specified uid exists
* `increment(uid, key)`
  Increment a value (or values) in the collection.
  * type(key) != list:   increment collection[uid][key]
  * type(key) == list:   increment collection[uid][k] for k in key
* `append(uid, key, value)`
  Append a value to collection[uid][key] (which is assumed to be a list)



### 