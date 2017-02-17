*Note: what arguments `initExp` will take (and how they're specified) is covered in [Algorithms].* 

Here we detail the purpose of `initExp`, how arguments get passed in and how to store values for later use.

## Purpose
The purpose of `initExp` is to initialize and save all variables you need to later computation (e.g., a specific regularization parameter).

## How args get passed in
When the experiment is initialized (i.e., as in [`NEXT/examples/`]), parameters are specified.
These values are then passed directly to "myApp.py" (the app your algorithm fits into). The app
designer then gets to decide what is passed to the algorithm. The app designer must then specify
exactly what they pass to the algorithms in `Algs.yaml` (e.g., [`next/apps/Apps/DuelingBanditsPureExploration/algs/Algs.yaml`].

Note that it is possible to define algorithms custom to your algorithm. We discuss this more in [Algorithms].

More detail on how values are specified in Algs.yaml can be found at [pijemont], a library that Daniel developed.

## Return value
Note that the return value is also specified in Algs.yaml. See pijemont for more detail.

## Using specific values later
*Note: this is a brief description of the [Butler API].*

The butler is passed in as the first parameter (after self) to every algorithm function.
This means that values you set here can be accessed at any time.

### Saving values
*Note: you can save arbitrary values/keys.*

Use `butler.algorithms.set(key='foo', value='bar')`. For example, 
you can do something like `butler.algorithms.set(key='features', value=np.random.rand(10))`

### Getting values

Use `x = butler.algorithms.get(key='foo')`. Then `x == 'bar'`, going off the example above.

## Typical use
*Example can be seen at
[`next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py`].*

Typically these functions set values that are used later. For example, the algorithm above ranks items by their average score and number of times they've been rated. `initExp` in this example sets the number of times it's been rated to -1 and the average score to 0.

[`next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py`]:https://github.com/nextml/NEXT/blob/master/next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py

[pijemont]:https://github.com/daniel3735928559/pijemont
[`next/apps/Apps/DuelingBanditsPureExploration/algs/Algs.yaml`]:https://github.com/nextml/NEXT/blob/master/next/apps/Apps/PoolBasedTripletMDS/algs/Algs.yaml
[`NEXT/examples/`]:https://github.com/nextml/NEXT/tree/master/examples
[Algorithms]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithms
[Butler API]:https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Butler
