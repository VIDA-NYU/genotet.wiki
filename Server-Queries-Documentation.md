* [Network Queries](https://github.com/ViDA-NYU/genotet/wiki/Network-Queries)
* [Binding Queries](https://github.com/ViDA-NYU/genotet/wiki/Binding-Queries)
* [Expression Queries](https://github.com/ViDA-NYU/genotet/wiki/Expression-Queries)
* [File Upload](https://github.com/ViDA-NYU/genotet/wiki/File-Upload)

# POST requests

## File upload
- {string} _type_ = 'upload'
- {string} _fileType_ = 'network' / 'binding' / 'expression' / 'bed'

**Return**
```js
// Upload and save successful
{
  success: true
}
// Upload and save failed
{
  success: false,
  message: string // reason of failure, for logging
}
```