## 🔥 Revert Request

The `method` field to use for this is `revert`.

You can revert an add or update request by simply sending a revert request to the server which looks like:

Queria Format with unique:
```
database.collection.revert(identifier, {"unique":"Unique value for callbacks, this is optional. This will also not be added to the value, don't worry."})
```

Queria Format without unique:
```
database.collection.revert(identifier)
```

Or if you like, feel free to use the `JSON` format which has fields as written below:

|   FIELD    	|  TYPE  	|                                     DESCRIPTION                                     	|
|:----------:	|:------:	|:-----------------------------------------------------------------------------------:	|
|   method   	| string 	|                             The type of request to send.                            	|
|  database  	| string 	|                           The database to store the item.                           	|
| collection 	| string 	|                          The collection to store the item.                          	|
| identifier 	| string 	|                      The identifier name of the item to revert.                     	|
|   unique   	| string 	| The unique value to return (used for getting back exact responses from the server). 	|

### Example
```json
{
  "method": "revert",
  "database": "Database Name",
  "collection": "Collection Name",
  "idenitifer": "Item Name",
  "unique": "Unique String Here"
}
```

### Response
|   FIELD  	|   TYPE  	|                                    DESCRIPTION                                   	|
|:--------:	|:-------:	|:--------------------------------------------------------------------------------:	|
| response 	|   json  	|            Replies back with the same JSON value from the value field.           	|
|   kode   	| integer 	| The server reply code (1 for success, 0 for no results, -1 for invalid request). 	|
|  replyTo 	|  string 	|                    The unique code sent back (for callbacks).                    	|

### Example
The response of this request will be the last version of the file.
```json
{
  "response": "{\"version\":1}",
  "kode": 1,
  "replyTo": "Unique ID here."
}
```

### Limitations
* The versions are saved on application-level cache and is dumped when the application is closed normally and not abruptly.
* Each item is limited to one version and will be overriden each time an *ADD* or *UPDATE* request is sent that will override the item.