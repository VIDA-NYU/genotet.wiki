* [File Upload](#file-upload)

## File Upload
Uploads a file.

**Params**
```js
// POST request to genotet/upload via multi-part form
type: string,         // 'network' / 'binding' / 'expression' / 'bed',
name: string,         // name of the data
description: string,
file: File            // multi-part form file
```
**Return**
```js
{ // empty or error }
```