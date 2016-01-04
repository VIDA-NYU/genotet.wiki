* [Network Queries](https://github.com/ViDA-NYU/genotet/wiki/Network-Queries)
* [Binding Queries](https://github.com/ViDA-NYU/genotet/wiki/Binding-Queries)
* [Expression Queries](https://github.com/ViDA-NYU/genotet/wiki/Expression-Queries)

### Get network
Gets the sub-network with the given genes.
- {string} _type_ = 'network'
- {string} _networkName_ Name of the network.
- {string} _geneRegex_ Regex that selecting the genes of the network.
- {string} _fileType_ Type of source file, including bin and text.


## Expression Matrix

### List matrix
Gets the list of uploaded expression matrices.
- {string} _type_ = 'list-expression'

**Return**
```js
[{
  fileName: string,
  matrixName: string,
  description: string
}, ...]
```

### Get matrix
Gets the expression matrix, with given genes and experiment conditions.
- {string} _type_ = 'expression'
- {string} _matrixName_ Name of the expression matrix.
- {string} _geneRegex_ Regex selecting the genes (rows).
- {string} _conditionRegex_ Regex selecting the experiment conditions (columns).

**Return**
```js
{
  values: Array<Array<number>>, // 2D matrix data
  valueMin: number, // of values in selected rows and columns
  valueMax: number,
  allValueMin: number, // of all matrix valuse
  allValueMax: number,
  geneNames: [string, ...], // As row labels
  conditionNames: [string, ...] // As column labels
}
```

### Read matrix
Gets the expression matrix, with given genes and experiment conditions.
- {string} _type_ = 'read-expression'
- {string} _name_ Name of the expression matrix.
- {string} _geneRegex_ Regex selecting the genes (rows).
- {string} _conditionRegex_ Regex selecting the experiment conditions (columns).

**Return**
```js
{
  values: Array<Array<number>>, // 2D matrix data
  valueMin: number, // of values in selected rows and columns
  valueMax: number,
  allValueMin: number, // of all matrix valuse
  allValueMax: number,
  geneNames: [string, ...], // As row labels
  conditionNames: [string, ...] // As column labels
}
```

### Gene profile
Gets the profile plot data for a given gene.
- {string} _type_ = 'profile'
- {string} _matrixName_ Name of the expression matrix.
- {string} _gene_ Name of the gene to profile.


**Return**
```js
{
  gene: string,
  values: [number, ...], // value for each column, sequentially
  valuesTFA: [{
    value: number,
    column: number // column index. TFA values exist for a subset of values.
  }, ...]
}
```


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