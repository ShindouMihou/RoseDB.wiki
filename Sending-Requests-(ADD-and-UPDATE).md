## 🎁 Add and Update Requests
You can use the Queria format:
```
database.collection.add(identifier, {"someKey":"value","unique":"Unique value for callbacks, 
this is optional. This will also not be added to the value, don't worry."})
```

If you don't need the unique value for callbacks, feel free to use below:
```
database.collection.add(identifier, {"someKey":"someValue"})
```

Or you can choose to use the `JSON` format which has fields as written below.

The `method` field for this must be `add` or `update`.

|   FIELD    	|  TYPE  	|                                     DESCRIPTION                                     	|
|:----------:	|:------:	|:-----------------------------------------------------------------------------------:	|
|   method   	| string 	|                             The type of request to send.                            	|
|  database  	| string 	|                           The database to store the item.                           	|
| collection 	| string 	|                          The collection to store the item.                          	|
| identifier 	| string 	|                           The identifier name of the item.                          	|
|    value   	| json   	|                        The value of the item (JSON) required.                       	|
|   unique   	| string 	| The unique value to return (used for getting back exact responses from the server). 	|

### Update Single Field Request
You can use the Queria format:
```
database.collection.update(identifier, {"key":"value","unique":"Unique value for callbacks, this is optional. This will also not be added to the value, don't worry."})
```

If you don't need the unique value for callbacks, feel free to use below:
```
database.collection.update(identifier, {"key":"value"})
```

Or you can choose to use the `JSON` format which has fields as written below.

|   FIELD    	|  TYPE  	|                                     DESCRIPTION                                     	|
|:----------:	|:------:	|:-----------------------------------------------------------------------------------:	|
|   method   	| string 	|                             The type of request to send.                            	|
|  database  	| string 	|                           The database to store the item.                           	|
| collection 	| string 	|                          The collection to store the item.                          	|
| identifier 	| string 	|                           The identifier name of the item.                          	|
|     key    	| string 	|                            The name of the key to update.                           	|
|    value   	|   any  	|                             The value to set on the key.                            	|
|   unique   	| string 	| The unique value to return (used for getting back exact responses from the server). 	|

### Update Multiple Fields Request
You can use the Queria format:
```
database.collection.add(identifier, {"key":["key1","key2"],"value":["value1","value2"],"unique":"Unique value for callbacks, this is optional. This will also not be added to the value, don't worry."})
```

If you don't need the unique value for callbacks, feel free to use below:
```
database.collection.add(identifier, {"key":["key1","key2"],"value":["value1","value2"]})
```

Or you can choose to use the `JSON` format which has fields as written below.
|   FIELD    	|       TYPE      	|                                     DESCRIPTION                                     	|
|:----------:	|:---------------:	|:-----------------------------------------------------------------------------------:	|
|   method   	|      string     	|                             The type of request to send.                            	|
|  database  	|      string     	|                           The database to store the item.                           	|
| collection 	|      string     	|                          The collection to store the item.                          	|
| identifier 	|      string     	|                           The identifier name of the item.                          	|
|    keys    	| array of string 	|                           The names of the keys to update.                          	|
|   values   	|   array of any  	|                            The values to set on the keys.                           	|
|   unique   	|      string     	| The unique value to return (used for getting back exact responses from the server). 	|

### Example of Multiple Fields Update Request
```json
{
    "method": "update",
    "database": "Database Name",
    "collection": "Collection Name",
    "identifier": "Item Name",
    "key": [
        "id",
        "code",
        "file"
    ],
    "value": [
        "1",
        "valuable",
        "textfile"
    ],
    "unique": "255asd2"
}
```

### Add and Update Response
|   FIELD  	|   TYPE  	|                                    DESCRIPTION                                   	|
|:--------:	|:-------:	|:--------------------------------------------------------------------------------:	|
| response 	|   json  	|            Replies back with the same JSON value from the value field.           	|
|   kode   	| integer 	| The server reply code (1 for success, 0 for no results, -1 for invalid request). 	|
|  replyTo 	|  string 	|                    The unique code sent back (for callbacks).                    	|
