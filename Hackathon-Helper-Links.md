https://altair-viz.github.io/API.html

## New email group
* https://groups.google.com/forum/#!forum/altair-viz

## Vega-Lite

- Website with tutorials, docs, examples: https://vega.github.io/vega-lite/
- Online editor: https://vega.github.io/editor/#/

## Vega

- https://vega.github.io/vega

## JSON Schema

- for Version 1
  - https://github.com/altair-viz/altair/blob/master/altair/v1/schema/vega-lite-schema.json
  - or https://vega.github.io/schema/vega-lite/v1.2.1.json (allows in-browser mouse drilldown)
- Version 2
  - https://github.com/vega/schema/tree/master/vega-lite
- Related links  
  - https://code.tutsplus.com/tutorials/validating-data-with-json-schema-part-1--cms-25343
  - https://code.tutsplus.com/tutorials/validating-data-with-json-schema-part-2--cms-25640
  - http://queirozf.com/entries/json-schema-examples

#### JSONPATH Expression Tester
- https://jsonpath.curiousconcept.com/

  For instance
  to get all the property descriptions:

  ```$.definitions[*].properties[*].description```
 
   or all the references (keys that start with '$' are referenced with single quotation marks and bracket notation)

  ```$.definitions[*].properties[*].['$ref']```

   or fiter by presence of 'anyOf'

  ```$.definitions[*].properties.[?(@.anyOf)]```


## Java-Script Syntax

https://github.com/vega/vega-lite/issues/2280

## Altair docs

https://github.com/altair-viz/altair/tree/master/doc