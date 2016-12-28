The `templates` property is an object containing configuration objects used to transform data into a specific format to prepare it for export. This is the top level schema with all possible properties:

```json
{
  "templates": {
    "<template_name>": {
      "name": "",
      "template": "",
      "fileName": "",
      "customData": {}
    }
  }
}
```

**Notes**

* Replace <request_name> with any name desired. This name is only used for reference purposes

# Table of Contents
* [Property Documentation](#property-documentation)
  * [name](#name)
  * [template](#template)
  * [fileName](#filename)
  * [customData](#customData)

# Property Documentation

## name

*(string)* The human-friendly name of the object. This value is completely arbitrary.

## template

*(string)* The template is used to generate output using API data after transforms have been applied. The result of the template is exported to a file with the given *fileName* based on the configured exports. For more information on templating, see [Deep Dive | Templating](Deep-Dive-|-Templating).

## fileName

*(string)* The fileName is used to determine the name of the file to use when exporting the result of the template. This property supports templating. For more information on templating, see [Deep Dive | Templating](Deep-Dive-|-Templating).

## customData

*(Object)* An object of key/value pairs defining custom data to be made available to the request and template. Each key/value pair will be set to `def.vars` as `def.vars[key] = value`.