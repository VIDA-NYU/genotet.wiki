Genotet uses [Gulp](http://gulpjs.com) to manage automated build, test and development.

### Default Build
The default version will minify and optimize the js sources. If you are developing, use the dev build instead.
```bash
gulp
```

### Dev Build
```bash
gulp dev
```

### Lint Build
To only run lint on the code:
```bash
# lint the front-end sources
gulp lint-front
# lint the server sources
gulp lint-server
```

### Test Build
To test the build:
```bash
gulp test
```
