# Overview

The Open Data Exporter is a configurable node.js service that executes PureCloud API requests, performs data calculations and transformations, and exports the data into templates. 

# Implementation Steps

1. Fulfil [prerequisites](prerequisites)
2. Create a [configuration file](Configuration-Files)
	1. [Deep Dive | Requests](Deep-Dive-|-Requests)
	2. [Deep Dive | Transforms](Deep-Dive-|-Transforms)
	3. [Deep Dive | Templates](Deep-Dive-|-Templates)
	4. [Deep Dive | Exports](Deep-Dive-|-Exports)
	5. [Deep Dive | Configurations](Deep-Dive-|-Configurations)
	6. [Deep Dive | Jobs](Deep-Dive-|-Jobs)
3. [Running the application](Running-the-application)

# Examples

* [Abandon Report](example-|-abandon-report)
* [Call Detail Report](example-|-call-detail-report)
* [Presence Report](example-|-presence_report)
* [Verint Agent Scorecard Report](example-|-verint-agent-scorecard-report)
* [Verint Media Statistics report](example-|-verint-media-statistics-report)

# Additional Resources

## Guides

* Dev guide: [Source Code Overview](dev-guide-source-code)
* [Deep Dive | Templating](Deep-Dive-|-Templating)

## External Resources

* PureCloud [Platform API](https://developer.mypurecloud.com/api/rest/v2/) - API documentation
* PureCloud [Developer Tools](https://developer.mypurecloud.com/developer-tools/) - Tools for helping you work with the PureCloud APIs

## Dependency Information

* [PureCloud API SDK](https://developer.mypurecloud.com/api/rest/client-libraries/javascript/latest/) - Used to make Platform API calls to PureCloud
* [q](https://www.npmjs.com/package/q) - Module for promises
* [Moment.js](http://momentjs.com/) - Used for date manipulation
* [Moment Timezone](http://momentjs.com/timezone/) - Extension of Moment.js to handle timezones
* [colors](https://www.npmjs.com/package/colors) - Used to color console messages
* [strip-ansi](https://www.npmjs.com/package/strip-ansi) - Used by logging
* [lodash](https://www.npmjs.com/package/lodash) - Helpful functions
* [JSON Schema Reference Parser](https://www.npmjs.com/package/json-schema-ref-parser) - Used to dereference config files
* [doT](http://olado.github.io/doT/) - Used to process templates
* [mkdirp](https://www.npmjs.com/package/mkdirp) - Recursively mkdir
