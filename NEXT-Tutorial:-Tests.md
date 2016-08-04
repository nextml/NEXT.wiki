As with all software systems, we test most of our functions. Specifically, we do end-to-end tests that simulate a client answering questions. We use the testing framework [pytest] to run the tests.

Below we will walk through how include your tests in pytest, how to run them with pytest and some features of pytest.

## Generating your own tests
Each test file is designed to be independent of NEXT -- they are designed to
have a machine running NEXT (as specified by `NEXT_BACKEND_GLOBAL_HOST`) and be
run from your local machine.

These tests init an experiment on a machine running NEXT (specified by
`NEXT_BACKEND_GLOBAL_HOST`) then simulate a client interacting with NEXT.

We found it easiest to modify existing code. For each file in
`fooApp/tests/test_api/py`, we changed

1. How the experiment was initialized with `initExp`
2. What the user sent back while answering a `getQuery` call.

## Structure
[Conventions for Python test discovery], brief overview: All files named `test_*.py` or `*_test.py` are imported, and all functions named `test_*()` are run without arguments (unless configured).

Of course, it is possible to write a test that does not follow this convention then run this test with `python some_test_file.py`.

## Features
* The default command recurses to find all tests (i.e., `py.test` runs all tests as defined above)
* The standard output `stdout` is (by default) ignored. You can view it by running `py.test -s`.
* pytest allows for package type imports -- i.e., we can say `from next.utils import timeit`
* pytest can run as many or as few tests as possible
    * one test can be run with `py.test test_api.py`. Even when `cd`'d deep in NEXT this still allow package level imports
    * only finds tests recursively for the current directory. Never in parent directories!



[Conventions for Python test discovery]:http://docs.pytest.org/en/latest/goodpractices.html#python-test-discovery
[pytest]:http://docs.pytest.org/en/latest/
