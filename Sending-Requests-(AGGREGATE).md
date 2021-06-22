# 🍇 Aggregate Requests

The `method` field for this must be `aggregate`.
There are two types of aggregation requests (collection-level and database-level aggregation), both of which has a similar request.

### Collection Request
You can use the Queria format:
```
database.collection.aggregate()
```

Or if you like, feel free to use the `JSON` format which has fields as written below:
|   FIELD    	|  TYPE  	|                                     DESCRIPTION                                     	|
|:----------:	|:------:	|:-----------------------------------------------------------------------------------:	|
|   method   	| string 	|                             The type of request to send.                            	|
|  database  	| string 	|                              The database to aggregate.                          	    |
| collection 	| string 	|                             The collection to aggregate.                         	    |
|   unique   	| string 	| The unique value to return (used for getting back exact responses from the server). 	|

### Collection Response

|          FIELD         	|     TYPE    	|                                    DESCRIPTION                                   	|
|:----------------------:	|:-----------:	|:--------------------------------------------------------------------------------:	|
| {{name of collection}} 	| nested json 	|                Replies with a JSON object that has all the items.                	|
|          kode          	|   integer   	| The server reply code (1 for success, 0 for no results, -1 for invalid request). 	|
|         replyTo        	|    string   	|                    The unique code sent back (for callbacks).                    	|

### Collection Example Response
```json
{
    "kode": 1,
    "replyTo": "Unique Identifier Here",
    "test": {
        "test": "{\"item\":1}",
        "test2": "{\"item\":2}",
        "test3": "{\"item\":3}"
    }
}
```

### Database Request
You can use the Queria format:
```
database.aggregate()
```

Or if you like, feel free to use the JSON format which has fields as written below:
|   FIELD    	|  TYPE  	|                                     DESCRIPTION                                     	|
|:----------:	|:------:	|:-----------------------------------------------------------------------------------:	|
|   method   	| string 	|                             The type of request to send.                            	|
|  database  	| string 	|                              The database to aggregate.                              	|
|   unique   	| string 	| The unique value to return (used for getting back exact responses from the server). 	|

### Database Response
|         FIELD        	|         TYPE         	|                                    DESCRIPTION                                   	|
|:--------------------:	|:--------------------:	|:--------------------------------------------------------------------------------:	|
| {{name of database}} 	| multiple nested json 	|                Replies with a JSON object that has all the items.                	|
|         kode         	|        integer       	| The server reply code (1 for success, 0 for no results, -1 for invalid request). 	|
|        replyTo       	|        string        	|                    The unique code sent back (for callbacks).                    	|

### Database Sample Response
```json
{
    "kode": 1,
    "replyTo": "Unique Identifier Here",
    "rose_db": {
        "test": {
            "test": "{\"item\":1}",
            "test2": "{\"item\":2}",
            "test3": "{\"item\":3}"
        },
        "tomato": {
            "tomato": "{\"item\":1}"
        }
    }
}
```