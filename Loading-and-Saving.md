# Loading and Saving

The library supports loading OpenCodeList JSON into the object model and serializing documents back to JSON.

## Load a known document type

For a code list:

```ts
import {
  CodeListDocument
} from "@stuebersystems/opencodelist-ts";

const document = await CodeListDocument.load("countries.json");
```

For a code list set:

```ts
import {
  CodeListSetDocument
} from "@stuebersystems/opencodelist-ts";

const document = await CodeListSetDocument.load("catalog.json");
```

## Load an unknown document type

Use `CodeListLoader` when you do not know in advance whether the JSON contains a code list or a code list set.

```ts
import {
  CodeListLoader
} from "@stuebersystems/opencodelist-ts";

const document = await CodeListLoader.load("document.json");
```

The loader inspects the root document structure and creates the appropriate document class.

## Parsing and loading

Loading combines file access with parsing.

Parsing itself operates on JSON content and checks the OpenCodeList document structure required by the object model. Parser errors are distinct from later semantic validation errors.

## Save a document

```ts
await document.save("countries.json");
```

The serializer writes the object model using the property names and data structures defined by OpenCodeList.

## Meta-only output

OpenCodeList distinguishes between a complete document and a metadata-only document.

For a `CodeListDocument`, metadata-only output omits the `dataSet`.

For a `CodeListSetDocument`, metadata-only output omits the `referenceSet`.

This is useful when a service needs to publish or exchange document metadata without transferring the complete code list contents.

## JSON representation

A code list has the general structure:

```json
{
  "$opencodelist": "0.4.0",
  "codeList": {
    "identification": {
      "shortName": "Countries",
      "canonicalUri": "urn:example:countries",
      "canonicalVersionUri": "urn:example:countries:2026"
    },
    "columnSet": {
      "columns": [],
      "keys": []
    },
    "dataSet": {
      "rows": []
    }
  }
}
```

A code list set uses `codeListSet` instead of `codeList`.

## Parser errors

Invalid JSON, an invalid root structure, or a document that cannot be mapped to the OpenCodeList object model causes a parser error.

Keep parser errors separate from semantic validation. A document can be syntactically parseable while still violating semantic OpenCodeList rules.
