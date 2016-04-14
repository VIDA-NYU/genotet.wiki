* [Network Queries](https://github.com/ViDA-NYU/genotet/wiki/Network-Queries)
* [Binding Queries](https://github.com/ViDA-NYU/genotet/wiki/Binding-Queries)
* [Expression Queries](https://github.com/ViDA-NYU/genotet/wiki/Expression-Queries)
* [Mapping Queries](https://github.com/ViDA-NYU/genotet/wiki/Mapping-Queries)
* [File Upload](https://github.com/ViDA-NYU/genotet/wiki/File-Upload)

### Error Handling
The Genotet nodejs server serves the data via JSONP. JSONP does not support fail promise.
Therefore we send back error within a 200 JSONP response in case of bad request.
The network connection error and timeout are handled by the fail promise.
All server queries shall return corresponding JSON result (via JSONP) on success.
If a query failed, an error field shall be set under the returned object, which is handled by the front-end API to display the error message.
```js
{
  error: string // descriptive error message
}
```