
# GET requests

## Network

### List network
Gets the info for all uploaded networks.
- {string} _type_ = 'list-network'

**Return**
```js
[{
  fileName: string,
  networkName: string,
  description: string
}, ...]
```

### Get network
Gets the sub-network with the given genes.
- {string} _type_ = 'network'
- {string} _networkName_ Name of the network.
- {string} _geneRegex_ Regex that selecting the genes of the network.
- {string} _fileType_ Type of source file, including bin and text.

**Return**
```js
{
  nodes: [{
    id: string,
    isTF: boolean, 
    label: string
  }, ...],
  edges: [{
    id: string // source.id + ',' + target.id
    source: string
    target: string
    weight: Array of number
  }, ...],
  valueNames: Array<string>, // name of each weight attribute
  weightMax: number, // max weight,
  weightMin: number  // min weight
}
```

### Incident edges
Finds the incident edges of a given gene.
- {string} _type_ = 'incidentEdges'
- {string} _networkName_ Name of the network.
- {string} _geneName_ Name of the gene

**Return**
```js
[{
  id: string,
  source: string,
  target: string
  weight: number
}, ...]
```

### Combined regulation
Finds the targets regulated by all the given TFs.
- {string} _type_ = 'combinedRegulation'
- {string} _networkName_ Name of the network.
- {string} _geneRegex_ Regex that selects the TFs.

**Return**
```js
[{
  id: string,
  isTF: string,
  label: string
], ...]
```

## Binding (genome browser)

### List binding genes
Gets the list of supported binding genes.
- {string} _type_ = 'list-binding'

**Return**
```js
[{
  fileName: string,
  gene: string,
  description: string
}, ...]
```

### Binding histogram
Gets a sampled histogram of the binding data.
- {string} _type_ = 'binding'
- {string} _gene_ Gene name of the binding regulator.
- {string} _chr_ Chromosome.
- {number=} _xl_ Start coordinate of the binding range. If null, use the leftmost coordinate of the track.
- {number=} _xr_ End coordinate of the binding range. If null, use the rightmost coordinate of the track.
- {number=} _numSamples_ Number of samples. If not specified, use the default number.

**Return**
```js
{
  gene: string,
  chr: string,
  xMin: number,
  xMax: number,
  valueMax: number,
  allValueMax: number,
  values: [{
    x: number, // histogram's x coordinate
    value: number
  }, ...]
}
```
### Get exons
Get the full list of exons.
- {string} _type_ = 'exons'

**Return**
```js
[{
  name: string,
  name2: string,
  chr: string,
  strand: string, // '+' or '-'
  txStart: number,
  txEnd: number,
  cdsStart: number,
  cdsEnd: number,
  exonRanges: [{
    start: number,
    end: number
  }, ...]
}, ...]
```

### Gene locus
Searches the exon file for a given gene.
- {string} _type_ = 'locus'
- {string} _gene_ Name of the gene to be searched for.

**Return**
```js
// Locus found
{
  success: true,
  chr: string, // the locus chromosome the gene is at
  txStart: number,
  txEnd: number
}
// Gene does not exist in exons file
{
  success: false
}
```

### List bed
Gets the info for all uploaded bed tracks.
- {string} _type_ = 'list-bed'

**Return**
```js
[{
  fileName: string,
  bedName: string,
  description: string
}, ...]
```

### Get bed motifs.
Gets the motif ranges in bed data.
- {string} _type_ = 'bed'
- {string} _bedName_ Name of the bed track data.
- {string} _chr_ Chromosome.
- {number} _xl_ Left coordinate of the query range. If null, use the leftmost coordinate of the track.
- {number} _xr_ Right coordinate of the query range. If null, use the rightmost coordinate of the track.

**Return**
```js
[{
  chromStart: number,
  chromEnd: number,
  label: string
}, ...]
```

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