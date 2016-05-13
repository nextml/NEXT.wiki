## Step 2: Write an interface

Now that we have the algorithms written, there are a few steps between
the barebones algorithm code and the NEXT REST API that allows a
participant to request a query in a browser and get back an HTML page
with the query displayed.  The two main steps are:

* We need to define what that request for a query has to look
  like--the **interface**

* We need code that takes the data out of that request and calls the
  algorithm code--the **application code**.

This section of the tutorial will discuss the interface specification.

