Recommendation: use JSON schemas to describe your request payloads so that you can 1) quickly accept/reject requests based on the data structure and values sent before processing complex logic; 2) share the schemas for developers to use for auto-generating interfaces/models/structures; and 3) the documentation from the schema can be used to auto-generate Swagger UI for things like the API playground where your audience can quickly test the API methods from the browser (should help with engagement).  Ref to JSON schemas: https://json-schema.org/learn/getting-started-step-by-step  Ref to simple npm validator: https://scriptable.com/javascript/how-to-validate-json-input-with-nodejs-schema/ Simple example schema for the slicer request, which isn't a big deal, but it hints at the usefulness for things like the Order request. 

```
{
  "$id": "https://www.slant3dapi.com/api/slicer.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "description": "A representation of an STL file to slice.",
  "type": "object",
  "properties": {
    "fileUrl": {
      "type": "string",
      "description": "URL to a publicly downloadable STL file. URL redirects are not followed."
    }
  }
}
```