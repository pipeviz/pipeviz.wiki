To work on a top-level type (in the validation schema)

1. change in main schema.json
 1. validate main schema.json
1. change in validate cmd's schema.json
1. add/modify type in interpret pkg for new type
 1. create new struct type w/matching json fields
 1. add/modify element in message struct for new struct type
 1. update Each() as needed to emit/manipulate element
1. deal with splitter 
 1. create vertex type, if needed
 1. create/update handler, if needed
 1. ensure handler is registered in big switch func
 1. update tests for type
   1. update/make new "D_" type
    1. update/make new "F_" fixture type
    1. update/make new type-specific testing routine
1. deal with identifier
 1. create/update Identifier type+methods
 1. create/update specialized Identify callback
1. deal with resolver (may not be needed)
 1. create/update resolve*() func
 1. update the Resolve() func if needed to ensure callout is made
 1. update any helpers that may exist based on this type
1. update `pvc.wrapForJSON()` to add the new case to the switch