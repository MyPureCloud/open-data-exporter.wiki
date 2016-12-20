Open Data Exporter uses [doT](http://olado.github.io/doT/) to compile and render templates. doT is similar to _handlebars_ or _mustache_ in that it uses double curly braces (`{{ }}`) for expressions, but doT is _much_ more powerful. doT allows not only variable evaluation, but also array iteration, variable assignment, and inline JavaScript function calls, all from within an expression. 

# Variables and Data

Before covering the ins and outs of templating, it's important to first understand the variables and data used in templates.

## The def object

The primary entry point for accessing any variables, data, or functions is the `def` object (def is for "definitions"). It contains the following standard properties:

* **now** A moment.js object initialized to the local environment's current time and timezone when the job is started
* **data** An object containing the responses from requests. The data from a request will generally be available at `def.data.request_key` where *request_key* is the key string as defined in the configuration's _executionPlan_ property.
* **job** The currently executing dereferenced job object from the config file
* **configuration** The currently executing dereferenced configuration object from the config file
* **vars** An object of key/value pairs that contains standard variables as well as any variables loaded from _customData_ properties on config objects

### def.vars - default properties

The `def.vars` object is initialized with several useful variables:

* **args** An object of key/value pairs representing the command line parameters passed to node, in lower case. Flags are set as a boolean (e.g. using `/debugApi` results in `"debugapi":true`). Parameters are set as the expected key/value (e.g. using `/logLevel=info` results in `"loglevel":"info"`).
* **date** A moment.js object cloned from `def.now`, but converted to the timezone specified in the custom data variable _timezoneOverride_ if a value was provided
* **interval** The [ISO-8601 duration](https://en.wikipedia.org/wiki/ISO_8601#Durations) used for calculating intervals. Defaults to 30 minutes with the value `PT30M`.

### def.vars - custom data loading

When a job's configuration is executed, def.vars is populated with custom data. The custom data is loaded from _customData_ properties on objects in the config file in the order below. Any duplicate keys will overwrite the previously set value.

1. **config.customData** Custom data on the root of the config
2. **job.customData** Custom data on the job
3. **configuration.customData** Custom data on the configuration being processed
4. **configuration.executionPlan** Custom data from each object is loaded in the order it is defined
5. **configuration.templates** Custom data from each object is loaded in the order it is defined
6. **configuration.exports** Custom data from each object is loaded in the order it is defined

### def.vars - derived properties

After _def.vars_ is initialized with default properties and custom data is loaded, the following properties are derived from properties set in _def.vars_:

* Variables derived from _defs.vars.date_
	* **startOfHour** A moment.js object at the beginning of the current hour
	* **previousStartOfHour** A moment.js object one hour before the beginning of the current hour
	* **startOfDay** A moment.js object at the beginning of the current day
	* **previousStartOfDay** A moment.js object one day before the beginning of the current day
	* **startOfWeek** A moment.js object at the beginning of the current week
	* **previousStartOfWeek** A moment.js object one week before the beginning of the current week
	* **startOfMonth** A moment.js object at the beginning of the current month
	* **previousStartOfMonth** A moment.js object one month before the beginning of the current month
	* **startOfQuarter** A moment.js object at the beginning of the current quarter
	* **previousStartOfQuarter** A moment.js object one quarter before the beginning of the current quarter
	* **startOfYear** A moment.js object at the beginning of the current year
	* **previousStartOfYear** A moment.js object one year before the beginning of the current year
* Variables derived from _defs.vars.date_ and _def.vars.interval_
	* **currentIntervalStart** A moment.js object at the beginning of the current interval, calculated based on intervals always starting at the most recent midnight
	* **previousIntervalStart** A moment.js object one interval before the beginning of the current interval
	* **currentInterval** An [ISO-8601 interval](https://en.wikipedia.org/wiki/ISO_8601#Time_intervals) spanning the defined interval duration (_def.vars.interval) that encompasses the current time (_def.vars.date_)
	* **previousInterval** An [ISO-8601 interval](https://en.wikipedia.org/wiki/ISO_8601#Time_intervals) spanning the interval prior to the current interval

### def.vars - special properties

The following custom data properties are explicitly used by the application:

* **interval** Overrides the default interval (PT30M). Must be a valid [ISO-8601 duration](https://en.wikipedia.org/wiki/ISO_8601#Durations).
* **timezoneOverride** Overrides the default timezone (environment context) for all date objects. Timezones are parsed using [moment-timezone](http://momentjs.com/timezone/) and should be in a valid [tz database format](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (e.g `America/Indianapolis`). Numeric offsets are not allowed because they do not reflect DST observance.
* **query** Do not attempt to set this. When executing transforms during the query templating process, `def.vars.query` is set to the query body object and is cleared afterwards.

## External Modules (JavaScript Functions)

For templates to use functions, they must be loaded into the _def_ object. This is done by loading the files listed in a configuration's _externalModules_ object as [node modules](https://nodejs.org/api/modules.html) into the _def_ object. They are loaded with the variable name matching the key in the configuration. 

Given this configuration:

```json
"externalModules": {
  "exampleFunctions": "./extensions/examples/examples.js"
}
```

The functions exported by the module in _examples.js_ can now be accessed via `def.exampleFunctions`. If the module defines a function named _helloWorld_, it can be invoked as `def.exampleFunctions.helloWorld()`. 

Additionally, all _.js_ files found in `./extensions/standard` are automatically loaded as modules with names matching the filenames.

**Tips**

* The module must export an anonymous object (`module.exports = new MyModule();`) as opposed to an anonymous prototype (`module.exports = MyModule;`).
* The location of the module must have access to all required node dependencies. The recommended pattern is to place them in the `src/extensions/<yourmodule>/` directory and add your dependencies to `src/package.json`. This will give your modules access to any modules defined in package.json and will automatically install them when running `npm install`.
* Don't include your module with a name that will conflict with anything else. For example, _vars_, _data_, _job_, and _configuration_ are all bad choices and will break the application.

# Basic Syntax

## Variable Evaluation

The most basic operation is to evaluate a variable. To do this, use the syntax `{{# varname }}` where _varname_ is the name of the variable to evaluate. This can include subobjects like `def.vars.myvar`.

Given `def.data` contains this object:

```json
{
  "name": "Steve",
  "age": 25,
  "address": {
    "street": "123 Strasse St.",
    "city": "Denver",
    "state": "CO",
    "zip": "80123"
  }
}
```

This template:

```Handlebars
Steve is {{#def.data.age}} years old and lives on {{#def.data.address.street}}.
```

will evaluate to:

```
Steve is 25 years old and lives on 123 Strasse St..
```
    