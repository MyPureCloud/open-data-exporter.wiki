Configuration files, extensions, and templates can be found in the repo at https://github.com/MyPureCloud/open-data-exporter/tree/master/src/examples/abandon_report.

# Table of Contents
* [Overview](#overview)
* [Configuration](#configuration)
  * [requests](#requests)
    * [abandons_request](#abandons_request)
  * [transforms](#transforms)
    * [abandons_transform](#abandons_transform)
    * [write_data](#write_data)
  * [templates](#templates)
    * [abandons_template](#abandons_template)
  * [exports](#exports)
    * [abandons_export](#abandons_export)
  * [configurations](#configurations)
    * [abandons_config](#abandons_config)
  * [jobs](#jobs)
    * [abandons_job](#abandons_job)
  * [customData](#customdata)
* [Example](#example)

# Overview

This report retrieves conversation data where an ACD segment was abandoned and writes out detail information to a flat file.

# Configuration

## requests

### abandons_request

* This request is of type `conversationDetail`, which makes an analytics query for conversation details. 
* This query uses segment filters to match segments with `disconnectType=peer`, `purpose=acd`, and `mediaType=voice`. 
* The strategy is single, but getAllPages is true, so the query is repeated until the analytics resource returns an empty data set to indicate that all results have been retrieved. The results from each request are aggregated into a single data set.
* The body of the query uses the value from `def.vars.previousInterval` to dynamically gather data from the previous interval relative to whenever the job is executed.

## transforms

### abandons_transform

This transform has a single expression that invokes the `setCustomerParticipants` extension function with the data from `abandons_request`.

### write_data

This transform has a single expression that invokes the `dataOperations` module's `write_data` function to write out the data object to a file for debugging purposes.

## templates

### abandons_template

This template defines an inline template and defines a filename with a template that includes the execution date.

## exports

### abandons_export

This defines where the template output will be stored.

## configurations

### abandons_config

This configuration:

* Loads the extension file into `def.abandon_module`
* Defines an execution plan to execute `abandons_request`, then `abandons_transform`, then `write_data`
* Processes the `abandons_template` template
* Exports the template using `abandons_export`
* Defines a custom interval of 1 hour (`PT1H`)

## jobs

### abandons_job

This job executes the `abandons_config` configuration.

## customData

This configuration has a global custom data property of `"company": "Genesys"`. This makes the company name available via `def.vars.company`.

# Example

```
ABANDONED CONVERSATIONS
Run date: Fri Jan 13 2017 10:56:45 GMT-0700
Company: Genesys
Interval: 2017-01-13T10:40:00.000-0700/2017-01-13T10:50:00.000-0700
Job: Abandons job
Configuration: Abandons Configuration
Conversation ID|Queue|Customer Name|ANI
e84f837d-d780-45af-bbdf-cad1c9c9faf9|Product Sales|Australia|tel:+610209985555
bb899c5d-a1c5-4a76-91c5-f3bbc45729d4|Help Desk|Spencer TN|tel:+19319465555
1b0d0b4c-444f-45b0-abb4-298b58499c9a|Personal Advocates|Georgia|tel:+99598462065555
e3f27875-1092-4810-bd71-90153d4198f0|Product Sales|Luxembourg|tel:+352945555
9552f212-2e63-4985-b21f-c1d219edcc11|Help Desk|Australia|tel:+610525175555
```