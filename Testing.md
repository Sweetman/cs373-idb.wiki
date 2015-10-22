# Unit Tests
Our unit tests test the functionality of our RESTful API and ensures its validity and correctness. They can be found [here](https://github.com/Sweetman/cs373-idb/blob/master/idb/tests.py). However, it should be noted that our the tests will not work until Phase 2, when the database information and the RESTful API have been successfully integrated. 
[Coverage3](https://pypi.python.org/pypi/coverage/3.7.1) is a Python package that measures code coverage and determines which lines within our code are executable and which lines have actually been executed. By running Coverage with our tests, we can effectively determine their quality and how 'good' they really are.

###Mocking

**Figure ?? - Sample Unit Test 1**

![Sample Unit Test](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466405/lol_sample_unit_test.png)

**Mock Objects:**
Using mock objects is an important method of unit testing code. A mock object essentially substitutes for a real object and mimics its behavior in a controlled way. In many respects, these objects allow us to test different scenarios without having to worry about the intricacies, implementations or details about the actual object and provide a means of testing the differences between actual results and our expectations. 

In this case, we've used a mock response object to mimic the actual response of an HTTP GET request and can compare the actual results with our expectations.

###Functional Testing

**Figure ?? - Sample Unit Test 2**

![Sample Unit Test 2](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466582/league_unit_test_2.png)

**Functional Tests:**
Functional tests are another means of unit testing code. These incorporate and involve testing the functionality of a system and may interact with certain dependencies such as a database or a web service. 

In this case, our test revolves around making an HTTP GET request to our RESTful API, retrieving the response, and storing it in a JSON object. We can then use this JSON object and check the contents within to ensure correctness.