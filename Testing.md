Our unit tests test the functionality of our RESTful API and ensures its validity and correctness. They can be found [here](https://github.com/Sweetman/cs373-idb/blob/master/idb/tests.py). However, it should be noted that our the tests will not work until Phase 2, when the database information and the RESTful API have been successfully integrated. 

[Coverage3](https://pypi.python.org/pypi/coverage/3.7.1) is a Python package that measures code coverage and determines which lines within our code are executable and which lines have actually been executed. By running Coverage with our tests, we can effectively determine how 'good' are tests really are.

**Figure ?? - Sample Unit Test 1**
![Sample Unit Test](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466405/lol_sample_unit_test.png)

In order to test the functionality of our RESTful API, we're making a GET request to retrieve a specific set of data (in this case, we're obtaining champion data). After retrieving the data, they're stored into a Json object

**Figure ?? - Sample Unit Test 2**
![Sample Unit Test 2](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445466582/league_unit_test_2.png)