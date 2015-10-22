# Unit Tests
Our unit tests test the functionality of our RESTful API and ensures its validity and correctness. They can be found [here](https://github.com/Sweetman/cs373-idb/blob/master/idb/tests.py). However, it should be noted that our the tests will not work until Phase 2, when the database information and the RESTful API have been successfully integrated. 

**Coverage3:** 
[Coverage3](https://pypi.python.org/pypi/coverage/3.7.1) is a Python package that measures code coverage and determines which lines within our code are executable and which lines have actually been executed. By running Coverage with our tests, we can effectively determine how 'good' are tests really are.

**Figure ?? - Sample Unit Test 1**

![Sample Unit Test](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466405/lol_sample_unit_test.png)

**Mock Objects:**
Using mock objects is a very important method of unit testing code. A mock object essentially substitutes for a real object and mimics the behavior of the actual/real object in controlled ways. In many respects, these objects allow us to test different scenarios and essentially "knows" what's supposed to happen during the course of the test and indicate the differences between the actual results and the expectations.

In this case, we've used a mock response object to mimic the actual response of an HTTP GET request and comparing the our expectations with the actual results.

**Figure ?? - Sample Unit Test 2**

![Sample Unit Test 2](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466582/league_unit_test_2.png)

**Functional Tests:**
Functional tests are another means of unit testings codes. These incorporate and involve testing the functionality of a system and may interact with certain dependencies such as a database or a web service. 

In this case, our test revolves around making an HTTP GET request to our RESTful API, retrieving the response, and storing it in a JSON object. We can then use this JSON object and check the contents within.