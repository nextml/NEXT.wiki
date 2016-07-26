
## Typical use
Returns *the index* of the target to ask about. As mentioned in [Algorithms], this means that 
the algorithm only returns items like "ask about arm i" when i is an integer.

Note that sending the index is up to the application designer; they can send a full caption if
they wish.

For example in [`next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py`] it asks a certain
number of random queries before doing anything active and making choices about which targets to
query about.

## Variables
Any value set with `butler.algorithms.set(key='foo', value='bar')` is available through `butler.algorithms.get(key='foo')`

## Arguments/returns
Values that are passed in are up to the application designer for the algorithm yours fits into.
The values that the application designer sees come from the javascript the participant sends back.

Note that the arguments and return values are specified exactly in Algs.yaml. More description is
at [Algorithms], and there's also a brief description [initExp]. This is implemented by [pijemont],
which has documentation on exactly how to dictate arguments.

[`next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py`]:https://github.com/nextml/NEXT/blob/master/next/apps/Apps/DuelingBanditsPureExploration/algs/BR_LilUCB/BR_LilUCB.py
[initExp]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithm-initExp
[pijemont]:https://github.com/daniel3735928559/pijemont
[Algorithms]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial:-Algorithms
[Butler API]:https://github.com/nextml/NEXT/wiki/NEXT-Reference:-Butler
