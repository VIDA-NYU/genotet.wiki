* [List Network](#list-network)
* [Get Network](#get-network)
* [Incident Edges](#incident-edges)
* [Combined Regulation](#combined-regulation)

### List Network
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

### Get Network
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

### Incident Edges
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

### Combined Regulation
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