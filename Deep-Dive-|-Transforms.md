The `transforms` property is an object containing configuration objects used to pre-process data from the API before applying a template. This is the top level schema:

```json
{
  "transforms": {
    "<transform_name>": {
      "name": "",
      "type": "transform",
      "expressions": [
        ""
      ]
    }
  }
}
```

**Notes**

* Replace `<transform_name>` with any name desired. This name is only used for reference purposes

# Property Documentation

## name

_(string)_ The human-friendly name of the object. This value is completely arbitrary.

## type

_(string)_ The `type` property must be set to `transform`. This is required because the transforms can be mixed in requests in a configuration's execution plan.

## expressions

_(string[])_ The collection of expressions to execute. The expressions will be processed in the order in which they are defined in the collection. The expressions must conform to doT template syntax. For more information on templating, see [Deep Dive | Templating](Deep-Dive-|-Templating).

The purpose of expressions is to modify data in place, so the output of the template is discarded. Expressions should be used to invoke functions that will alter a data object or assign function output to a variable.