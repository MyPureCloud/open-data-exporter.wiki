The `exports` property is an object containing configuration objects used to export the output from templates. This is the top level schema with all possible properties:

```json
{
  "exports": {
    "<export_name>": {
      "name": "",
      "type": "file",
      "destination": "",
      "customData": {}
    }
  }
}
```

**Notes**

* Replace `<export_name>` with any name desired. This name is only used for reference purposes

# Table of Contents
* [Property Documentation](#property-documentation)
  * [name](#name)
  * [type](#type)
  * [destination](#destination)
  * [customData](#customdata)

# Property Documentation

## name

_(string)_ The human-friendly name of the object. This value is completely arbitrary.

## type

_(string)_ The type of export to perform. The following values are supported:

* **file** Exports the template result to a file. The template configuration must contain the `fileName` property.

## destination

_(string)_ The path, relative to the application's root or an absolute path, to which the output files will be written.

## customData

*(Object)* An object of key/value pairs defining custom data to be made available to the request and template. Each key/value pair will be set to `def.vars` as `def.vars[key] = value`.