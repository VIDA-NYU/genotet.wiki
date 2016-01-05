- [List Matrix](#list-matrix)
- [Get Matrix](#get-matrix)
- [Read Matrix](#read-matrix)
- [Gene Profile](#gene-profile)

### List Matrix
Gets the list of uploaded expression matrices.

**Params**
```js
type: string,  // ='list-expression'
```
**Return**
```js
!Array<{
  fileName: string,
  matrixName: string,
  description: string
}>
```

### Get Matrix
Gets the expression matrix, with given genes and experiment conditions.

**Params**
```js
type: string,           // ='expression'
fileName: string,       // File Name of the expression matrix.
geneRegex: string,      // Regex selecting the genes (rows).
conditionRegex: string  // Regex selecting the experiment conditions (columns).
```
**Return**
```js
{
  values: Array<Array<number>>,  // 2D matrix data
  valueMin: number,              // of values in selected rows and columns
  valueMax: number,
  allValueMin: number,           // of all matrix valuse
  allValueMax: number,
  geneNames: !Array<string>,     // As row labels
  conditionNames: !Array<string> // As column labels
}
```

### Read Matrix
**bowen: DUPLICATE WITH GET MATRIX? need to combine them**

Gets the expression matrix, with given genes and experiment conditions.

**Params**
```js
type: string,           // ='read-expression'
fileName: string,       // File name of the expression matrix.
geneRegex: string,      // Regex selecting the genes (rows).
conditionRegex: string  // Regex selecting the experiment conditions (columns).
```
**Return**
```js
{
  values: Array<Array<number>>,  // 2D matrix data
  valueMin: number,              // of values in selected rows and columns
  valueMax: number,
  allValueMin: number,           // of all matrix valuse
  allValueMax: number,
  geneNames: !Array<string>,     // As row labels
  conditionNames: !Array<string> // As column labels
}
```

### Gene Profile
Gets the profile plot data for a given gene.

**Params**
```js
type: string,        // ='profile'
matrixName: string,  // Name of the expression matrix.
gene: string,        // Name of the gene to profile.
**Return**
```js
{
  gene: string,
  values: !Array<number>,  // value for each column, sequentially
  valuesTFA: !Array<{
    value: number,
    column: number         // column index. TFA values exist for a subset of values.
  }>
}
```
