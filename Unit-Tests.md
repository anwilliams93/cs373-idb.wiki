# Fun Runs 2K15 Technical Wiki

## Unit Tests

Since models.py is not required, we created unit tests to test our API calls to guarantee that we are delivering what we expect to be delivering. This ensures that we know what the end users are receiving when they consume our API. We were a little confused at first trying to figure out how to test our API, since the decorated functions we would be testing took in requests and faking those seemed somewhat daunting. What we decided upon was simply sending an HTTP request to our live server and checking that we were receiving what we expected to be sending. We debated different approaches to unit testing, such as using a bash script and some output to show that the tests ran, but we ended up choosing a Python script so it would act as a tests.py.

We unit tested all of our currently implemented API end-points. This was performed by sending a GET request to each resource and ensuring what we returned is what we sent out by comparing the JSON objects. 

The API end-points we test are the following:
* /api : The root of our API
* /api/funruns : The resource for grabbing collections of Fun Run objects
* /api/funruns/{id} : The resource for grabbing a specific Fun Run
* /api/funruns/{id}/themes : The resource for grabbing Theme objects that are related to a particular Fun Run
* /api/funruns/{id}/challenges: The resource for grabbing Challenge objects that are related to a particular Fun Run
* /api/themes : The resource for grabbing collections of Theme objects
* /api/themes/{id} : The resource for grabbing a specific Theme object
* /api/themes/{id}/funruns : The resource for grabbing Fun Run objects that are related to a particular Theme
* /api/themes/{id}/challenges: The resource for grabbing Challenge objects that are related to a particular Theme
* /api/challenges : The resource for grabbing collections of Challenge objects
* /api/challenges/{id} : The resource for grabbing a specific Challenge object
* /api/challenges/{id}/funruns : The resource for grabbing Fun Run objects that are related to a particular Challenge
* /api/challenges/{id}/themes: The resource for grabbing Theme objects that are related to a particular Challenge

## Kicking Off Tests

The current implementation of our unit tests showing on the Technical page of the website involves kicking off a python file that grabs the tests needing to run and capturing its output, writing it to a file. The page, upon loading, not only kicks it off - it also takes the file's newly added contents and pushes it through to the page through flask templates.

We originally ran into a problem of tests hanging and realized that the test itself was trying to make a GET request when the server was only able to handle one request at a time - and it was hanging on a GET request for the content itself already. Therefore, we introduced more processes and threads to allow multithreading.