To enforce type checking on server code, we now apply closure compiler on the server code with node.js externs.
Closure compiler compiles all source files together.
However node modules use stuffs like
```js
var fs = require('fs');
```
to include libraries and modules. If we have two modules that both include fs, the concatenated source will have redeclared variable error when compiled.

Therefore, we remove all require includes and module.exports from all node module sources before closure compiler is run.
That is, the following:
```js
var fs = require('fs');
module.exports = myModule;

function myModule() {
  //...
}
```
becomes this before being compiled:
```js
function myModule() {
  //...
}
```
The required libraries and modules are instead defined by externs.
Some externs are from [existing public repos](https://github.com/google/closure-compiler/tree/master/contrib) and the others either written by ourselves or modified from existing externs.

Note that the compiled code is not used to run server. The compilation is only for type checking and ensuring code styles and quality.

The jasmine-node test sources are compiled in a same way.