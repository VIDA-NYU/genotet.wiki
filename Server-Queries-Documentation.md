* [Network Queries](https://github.com/ViDA-NYU/genotet/wiki/Network-Queries)
* [Binding Queries](https://github.com/ViDA-NYU/genotet/wiki/Binding-Queries)
* [Expression Queries](https://github.com/ViDA-NYU/genotet/wiki/Expression-Queries)
* [Mapping Queries](https://github.com/ViDA-NYU/genotet/wiki/Mapping-Queries);
* [File Upload](https://github.com/ViDA-NYU/genotet/wiki/File-Upload)

### Error Handling
All server queries shall return corresponding result in JSON on success.
If a query failed, an error object is to be returned under the result object.
```js
{
  error: {
    type: string,    // error type
    message: string  // descriptive error message shown to the user
  }
}
```