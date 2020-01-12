```json
// $Algorithm
{
    "id" : "$Id",
    "name" : "$String",
    "args" : "$Element[]",
    "blocks" : "$AlghorithmBlock[]",
    "result" : "$Element[]"
}

// $Connection
{
    "from" : [],
    "to" : [],
}

// $AlghorithmBlock
{
    "blockId" : "$blockId",
    "in" : "$Element[]",
    "out" : "$Element[]",
    "connections" : "$Connection",
}

// $Element
{
    "name" : "$String",
    "type" : "$Type",
    "value" : "$Value"
}
```