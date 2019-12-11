```json
// $Operation
{
    "id": "$Id",
    "name": "$String",
    "arguments": [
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