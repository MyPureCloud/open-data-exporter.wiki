The `requests` property is an object containing configuration objects used to make requests to the Platform API. This is the top level schema with all possible properties:


```json
{
  "requests": {
    "<request_name>": {
      "name": "",
      "type": "",
      "strategy": "",
      "collection": "",
      "target": "",
      "body": {},
      "parameters": {},
      "getAllPages": {},
      "transforms": {},
      "customData": {}
    }
  }
}
```

**Notes**

* Replace `<request_name>` with any name desired. This name is only used for reference purposes
* Not all request types support all properties. See the query type documentation below for details

# Property Documentation

## name

_(string)_ The human-friendly name of the object. This value is completely arbitrary.

## type

_(string)_ The type of the request determines which API will will be executed. The following values are supported:

* **conversationDetail** 
	* Executes POST /api/v2/analytics/conversations/details/query
	* Allowed properties:
		* name
		* type
		* strategy = query
		* body
		* transforms
		* customData
* **conversationAggregate** 
	* Executes POST /api/v2/analytics/conversations/aggregates/query
	* Allowed properties:
		* name
		* type
		* strategy = query
		* body
		* transforms
		* customData
* **userAggregate** 
	* Executes POST /api/v2/analytics/users/aggregates/query
	* Allowed properties:
		* name
		* type
		* strategy
		* collection (with strategy = repeat)
		* target (with strategy = repeat)
		* body
		* transforms
		* customData
* **getUsers** 
	* Executes GET /api/v2/users
	* Allowed properties:
		* name
		* type
		* strategy = query
		* parameters
		* getAllPages
		* transforms
		* customData

## strategy

_(string)_ The manner in which to execute the request. The following values are supported:

* **single** Executes the request once
* **repeat** Repeats the request for each member of a collection

**About repeating queries**

The query will be compiled as a template and executed independently for each member of the collection. The collection member will be set to `def.data` each time. This means that the request body and/or parameters should contain templates that make use of `def.data` to make each request unique. The result of each query will be set to the path defined in the property `target`.

## collection

_(string)_ The path to the collection to iterate for the a _repeat_ strategy request. This should be a collection contained within the `def` variable (e.g. `def.data.my_query_.results`). 

## target

_(string)_ The path to the property to set data to when using a repeating query. This property supports templating and will be compiled for each item in the collection.

## body

_(Object)_ The JSON body to send with the request. This property supports templating.

## parameters

_(Object)_ An object of key/value pairs to provide query and path parameters for the request. The names of the parameters should exactly match the parameters allowed for the request by the [JavaScript SDK](https://developer.mypurecloud.com/api/rest/client-libraries/javascript/latest/). The values should be consistent with the types required for each parameter.

## getAllPages

_(boolean, default: false)_ If `true`, the query will be executed multiple times (when necessary) to retrieve all pages in the result set. The result entities for pages > 1 will be aggregated into the result set from the first page.

## transforms

_(Object)_ An object of key/value pairs referencing the transforms to be applied _before_ executing the query. The transform's template will have the query object available for reading/writing as `def.vars.query`.

## customData

_(Object)_ An object of key/value pairs defining custom data to be made available to the request and template. Each key/value pair will be set to `def.vars` as `def.vars[key] = value`.