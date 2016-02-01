* [List Mapping](#list-mapping)
* [Get Mapping](#get-mapping)

### List Mapping
Gets the list of all the uploaded mapping files.

**Params**
```js
type: string // ='list-mapping'
```

**Return**
```js
?Array<string>
```

### Get Mapping
Gets the mapping rules from genes to binding files.

**Params**
```js
type: string     // ='mapping'
fileName: string // File name of the mapping file.
```

**Return**
```js
!Object<string>
```