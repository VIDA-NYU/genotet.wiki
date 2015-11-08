
# GET requests

## Network

### Get network
Gets the sub-network with the given genes.
- {string} _networkName_ Name of the network.
- {string} _geneRegex_ Regex that selecting the genes of the network.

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
    weight: number
  }, ...]
}
```

### Incident edges
Finds the incident edges of a given gene.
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

## Binding

### Get exons
Get the full list of exons.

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

## Expression Matrix