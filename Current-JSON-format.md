```json
// $Operation
{
    "id": "$operationId",
    "name": "$String",
    "args": [
        {
            "name": "$String",
            "type": "$Type",
            "defaultValue": "$Value"
        }
    ],
    "blocks": "$AlghorithmBlock[]",
    "result": [
        {
            "name": "$String",
            "type": "$Type"
        }
    ]
}

// $Connection
{
    "from": {
        "blockId": "$blockId",
        "resultName": "$String",
    },
    "to": {
	"blockId": "$blockId", 
        "argumentName": "$String",
    },
}

// $AlghorithmBlock
{
    "blockId": "$blockId",
    "connections": "$Connection[]",
}
```