Open Data Exporter uses [doT](http://olado.github.io/doT/) to compile and render templates. doT is similar to _handlebars_ or _mustache_ in that it uses double curly braces (`{{ }}`) for expressions, but doT is _much_ more powerful. doT allows not only variable evaluation, but also array iteration, variable assignment, and inline JavaScript function calls, all from within an expression. 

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
    