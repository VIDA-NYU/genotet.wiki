Genotet testing takes two major parts: front-end testing and server testing.
Front-end testing relies on the server testing, which first uploads data onto the server and generates proper DB records, so that the front-end can successfully get the test data.

## Test Everything
The simplest way to test everything is to use the batch script. Using this you do not need to worry about the test dependencies and execution order.
```bash
bash test/test.sh
```

## Server for Testing
Genotet requires a backend server at anytime to run properly, even during automated testing. The server accepts a config file which should direct data paths to _dist/data_ folder during testing.

To run the server during testing:
```bash
node server/server.js --config=test/config
```

The test data under _dist/data_ are from _test/data_ and will be copied to _dist/data_ when running:
```bash
gulp test
```

## Testing the Front-end

### Automated Testing
Genotet uses [QUnit](http://qunitjs.com/) and [PhantomJS2](http://phantomjs.org/) to automate front-end testing. The test cases (QUnit.test) will be concatenated into a single test file _genotet-test.js_, which will be included in index.html **only when gulp builds _test_**. Gulp removes the non-production related scripts and resources from _index.html_ when it builds _default_. However, it preserves testing related resources (wrapped by build:test comments) when it builds _test_. Therefore, _index.html_ is no longer a static file but a source file to be built upon at _src/index.html_.

The data for testing is initially located at _test/data_ and will be uploaded to _dist_ during the server upload testing. Without the server testing uploads, the front-end will not be able to retrieve the data it expects.

### Manual Testing
View creation on system loading (previously written in _test.js_) is now only enabled in _dev_ mode.
View creation on system loading is now part of _dev/view.js_.
Similar to automated testing, _dev/*.js_ is loaded **only when gulp builds _dev_**.

## Testing the Server
Genotet uses [Jasmine Node](https://github.com/mhevery/jasmine-node) and [Frisby](http://frisbyjs.com/) to test the backend server. Frisby sends requests directly to the backend server and checks its responses. 

The data for testing is located at _test/data_.

Make sure that jasmine-node is installed:
```bash
npm install -g jasmine-node
```

Tests can be run independent of gulp.
```bash
# It is necessary to clean the dist folder first,
# otherwise previously uploaded data will interfere with new tests.
gulp clean
jasmine-node test/jasmine-node
```
