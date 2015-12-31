Genotet uses [Gulp](http://gulpjs.com) to manage automated build, test and development.

You can checkout details of build info in **gulpfile.js**.

### Default Build
The default version will minify and optimize the js/css sources. If you are developing, use the dev build instead.
```bash
gulp
```

### Dev Build
The dev build does not minify the source codes so that it is easier to debug. However, it will concat the sources so that only one js/css file is loaded in the html.
```bash
gulp dev
```

### Lint Build
To only run lint on the code:
```bash
# lint the front-end sources
gulp lint-frontend
# lint the server sources
gulp lint-server
```
You may also lint-test or lint-gulp. Linting frontend scss requires the scss_lint package.
```
gem install scss_lint
```

### Test Build
To test the build:
```bash
gulp test
```
