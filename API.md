# Frontend - Backend

Link to [json](https://github.com/id23cat/DMC-core/wiki/Current-JSON-format).

**Algorithm** - a set of basic operations grouped by a user into ising UI.
Fields:
1. id - algorithm id.
2. name - algorithm name.
3. args[] - input arguments array of **elements** (`$Element[]`) needed for algorithm.
4. blocks[] - array of all basic operations used in current algorithm. One block is:
5. result[] - output array of **elements** (`$Element[]`).

```json
// $Algorithm
{
    "id" : "$Id",
    "name" : "$String",
    "args" : "$Element[]",
    "blocks" : "$AlghorithmBlock[]",
    "result" : "$Element[]"
}
```

---

**blocks** (`$AgorithmBlock[]`) - array of basic operations of an algorithm. Each one has: id, in - required input arguments for executing, out - result after executing block operation, connections - contains block IDs that current block is connected with.
```json
// $AlgorithmBlock
{
    "blockId": "$blockId",
    "in" : "$Element[]",
    "out" : "$Element[]",
    "connections": "$Connection[]",
}
```

---

**connections** (`$Connection`) - contains two arrays of block IDs: from - IDs of previous blocks, to - IDs of next blocks.
```json
// $Connection
{
    "from" : [],
    "to" : [],
}
```

---

**element** (`$Element[]`) - one element object.
```json
// $Element
{
    "name" : "$String",
    "type" : "$Type",
    "value" : "$Value"
}
```


# Core - Worker 

coming soon