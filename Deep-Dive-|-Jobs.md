The `jobs` property is an object that defines which configurations should be executed for a given schedule (or manually). This is the top level schema with all possible properties:

```json
{
  "jobs": {
    "<job_name>": {
      "name": "",
      "configurations": {},
      "cron": "",
      "customData": {}
    }
  }
}
```

**Notes**

* Replace `<job_name>` with any name desired. This name is only used for reference purposes

# Table of Contents
* [Property Documentation](#property-documentation)
  * [name](#name)
  * [configurations](#configurations)
  * [cron](#cron)

# Property Documentation

## name

_(string)_ The human-friendly name of the object. This value is completely arbitrary.

## configurations

_(Object)_ An object of key/value pairs referencing configurations. The configurations will be executed in the order in which they are defined. The value for each property should be a JSON pointer.

## cron

_(string)_ A cron string indicating when the job should be run. For more information on cron entries, see [Intro to cron](http://www.unixgeeks.org/security/newbie/unix/cron-1.html).