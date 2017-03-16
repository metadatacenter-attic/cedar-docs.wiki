
## Running the tests

### Unit Tests

Tests are written in Jasmine and run with the Karma test runner.

To avoid Google Analytics errors while running Karma tests the value of ```analyticsKey``` in the ```tracking-service.conf.json``` file should be the string ```false```.

To run the tests:

    npm test

To have karma watch for changes:

    $ karma start



### End-to-end (e2e) Tests

e2e tests use Protractor.  To run them, make sure you are on node version 6. Then install dependencies:

    $ nvm node 6    (if you need to update it)

    $ npm install

    $ npm install gulp -g

    $ npm install protractor -g

    $ webdriver-manager update

To run the tests:

    $ webdriver-manager start

Now open another terminal window.  Make sure you gulp first before running e2e the first time.
  
    $ gulp

Then you can run the e2e tests from gulp:

    $ gulp e2e

Take a look at the following links for more information about writing tests for Protractor:

http://ramonvictor.github.io/protractor/slides/#/1

http://www.protractortest.org/#/

