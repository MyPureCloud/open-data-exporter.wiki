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
      "getAllPages": bool,
      "transforms": {},
      "customData": {}
    }
  }
}
```

**Notes**

* Replace `<request_name>` with any name desired. This name is only used for reference purposes
* Not all request types support all properties. See the request type documentation below for details

# Table of Contents
* [Property Documentation](#property-documentation)
  * [name](#name)
  * [type](#type)
  * [strategy](#strategy)
  * [collection](#collection)
  * [target](#target)
  * [body](#body)
  * [parameters](#parameters)
  * [getAllPages](#getallpages)
  * [transforms](#transforms)
  * [customData](#customdata)
* [Request Types](#request-types)
  * [conversationDetail](#conversationdetail)
    * [Schema](#schema)
  * [conversationAggregate](#conversationaggregate)
    * [Schema](#schema-1)
  * [userAggregate](#useraggregate)
    * [Schema](#schema-2)
  * [getUsers](#getusers)
    * [Schema](#schema-3)
  * [getConversation](#getconversation)
    * [Schema](#schema-4)
      * [Single Requests](#single-requests)
      * [Repeating Requests](#repeating-requests)

# Property Documentation

## name

_(string)_ The human-friendly name of the object. This value is completely arbitrary.

## type

_(string)_ The type of the request determines which API will will be executed. The following values are supported:

* **conversationDetail** Executes POST /api/v2/analytics/conversations/details/query
* **conversationAggregate** Executes POST /api/v2/analytics/conversations/aggregates/query
* **userAggregate** Executes POST /api/v2/analytics/users/aggregates/query
* **getUsers** Executes GET /api/v2/users

## strategy

_(string)_ The manner in which to execute the request. The following values are supported:

* **single** Executes the request once
* **repeat** Repeats the request for each member of a collection

**About repeating requests**

The request will be compiled as a template and executed independently for each member of the collection. The collection member will be set to `def.data` each time. This means that the request body and/or parameters should contain templates that make use of `def.data` to make each request unique. The result of each request will be set to the path defined in the property `target`.

## collection

_(string)_ The path to the collection to iterate for the a _repeat_ strategy request. This should be a collection contained within the `def` variable (e.g. `def.data.my_request.results`). 

## target

_(string)_ The path to the property to set data to when using a repeating request. This property supports templating and will be compiled for each item in the collection.

## body

_(Object)_ The JSON body to send with the request. This property supports templating.

## parameters

_(Object)_ An object of key/value pairs to provide query and path parameters for the request. The names of the parameters should exactly match the parameters allowed for the request by the [JavaScript SDK](https://developer.mypurecloud.com/api/rest/client-libraries/javascript/latest/). The values should be consistent with the types required for each parameter.

## getAllPages

_(boolean, default: false)_ If `true`, the request will be executed multiple times (when necessary) to retrieve all pages in the result set. The result entities for pages > 1 will be aggregated into the result set from the first page.

## transforms

_(Object)_ An object of key/value pairs referencing the transforms to be applied _before_ executing the request. The transform's template will have the request object available for reading/writing as `def.vars.request`.

## customData

_(Object)_ An object of key/value pairs defining custom data to be made available to the request and template. Each key/value pair will be set to `def.vars` as `def.vars[key] = value`.

# Request Types

## conversationDetail

This request type makes an API request to [POST /api/v2/analytics/conversations/details/query](https://developer.mypurecloud.com/api/rest/v2/analytics/index.html#postAnalyticsConversationsDetailsQuery). The body should be a JSON object. To easily build the query bodies, use the Developer Tools [Analytics Query Builder](https://developer.mypurecloud.com/developer-tools/#/analytics-query-builder).

### Schema

The following schema is supported for the _conversationDetail_ request. Empty strings/objects and values in angle brackets ("&lt;text>") should be replaced with actual values. `getAllPages` should be set to a boolean value.

```json
{
  "name": "",
  "type": "conversationDetail",
  "strategy": "single",
  "body": {},
  "getAllPages": true,
  "transforms": {
    "<transform_name>": {
      "$ref": "#/transforms/<transform_name>"
    }
  },
  "customData": {
    "<key>": "<value>"
  }
}
```

## conversationAggregate

This request type makes an API request to [POST /api/v2/analytics/conversations/aggregates/query](https://developer.mypurecloud.com/api/rest/v2/analytics/index.html#postAnalyticsConversationsAggregatesQuery). The body should be a JSON object. To easily build the query bodies, use the Developer Tools [Analytics Query Builder](https://developer.mypurecloud.com/developer-tools/#/analytics-query-builder).

### Schema

The following schema is supported for the *conversationAggregate* request. Empty strings/objects and values in angle brackets ("&lt;text>") should be replaced with actual values. `getAllPages` should be set to a boolean value.

```json
{
  "name": "",
  "type": "conversationAggregate",
  "strategy": "single",
  "body": {},
  "getAllPages": true,
  "transforms": {
    "<transform_name>": {
      "$ref": "#/transforms/<transform_name>"
    }
  },
  "customData": {
    "<key>": "<value>"
  }
}
```

## userAggregate

This request type makes an API request to [POST /api/v2/analytics/users/aggregates/query](https://developer.mypurecloud.com/api/rest/v2/analytics/index.html#postAnalyticsUsersAggregatesQuery). The body should be a JSON object. To easily build the query bodies, use the Developer Tools [Analytics Query Builder](https://developer.mypurecloud.com/developer-tools/#/analytics-query-builder).

### Schema

The following schema is supported for the *userAggregate* request. Empty strings/objects and values in angle brackets ("&lt;text>") should be replaced with actual values. `getAllPages` should be set to a boolean value.

**Note:** The _collection_ and _target_ properties should only be set when `strategy == repeat`.

```json
{
  "name": "",
  "type": "userAggregate",
  "strategy": "",
  "collection": "",
  "target": "",
  "body": {},
  "getAllPages": true,
  "transforms": {
    "<transform_name>": {
      "$ref": "#/transforms/<transform_name>"
    }
  },
  "customData": {
    "<key>": "<value>"
  }
}
```

## getUsers

This request type makes an API request to [GET /api/v2/users](https://developer.mypurecloud.com/api/rest/v2/users/index.html#getUsers). 

### Schema

The following schema is supported for the *getUsers* request. Empty strings/objects and values in angle brackets ("&lt;text>") should be replaced with actual values. `getAllPages` should be set to a boolean value.

```json
{
  "name": "",
  "type": "getUsers",
  "strategy": "single",
  "parameters": {
    "<key>": "<value>"
  },
  "getAllPages": true,
  "transforms": {
    "<transform_name>": {
      "$ref": "#/transforms/<transform_name>"
    }
  },
  "customData": {
    "<key>": "<value>"
  }
}
```

## getConversation


This request type makes an API request to [GET /api/v2/conversations/{conversationId}](https://developer.mypurecloud.com/api/rest/v2/conversations/index.html#getConversationsConversationId). 

### Schema

The following schema is supported for the *getConversation* request. Empty strings/objects and values in angle brackets ("&lt;text>") should be replaced with actual values.

#### Single Requests

For `strategy=single`, provide a value for the `conversationId` parameter. The result will be stored in `def.data.<request_name>`. Do not provide a value for collection.

#### Repeating Requests

For `strategy=repeat`, provide a value for `collection` (some collection starting with `def.`). The collection should be an array of conversation IDs. The results for each item in the collection will be stored in `def.data.<request_name>.<conversation_id>`. 

```json
{
  "name": "",
  "type": "getConversation",
  "strategy": "",
  "collection": "",
  "parameters": {
    "<key>": "<value>"
  },
  "transforms": {
    "<transform_name>": {
      "$ref": "#/transforms/<transform_name>"
    }
  },
  "customData": {
    "<key>": "<value>"
  }
}
```
