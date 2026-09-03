# Documents

OpenCodeList defines two document types:

+ `CodeListDocument`
+ `CodeListSetDocument`

Both share common document metadata and serialization behavior.

## CodeListDocument

A `CodeListDocument` represents an OpenCodeList code list.

It contains:

+ annotation information
+ identification metadata
+ column definitions
+ keys
+ an optional default key
+ foreign keys
+ data rows

Typical access looks like this:

```ts
const document = new CodeListDocument();

document.identification.shortName = "Countries";

document.columns;
document.keys;
document.foreignKeys;
document.rows;
```

A code list without a `dataSet` is a **code list meta document**.

## CodeListSetDocument

A `CodeListSetDocument` represents a collection of references to other OpenCodeList documents.

It contains:

+ annotation information
+ identification metadata
+ document references

```ts
const document = new CodeListSetDocument();

document.identification.shortName = "MyCatalog";
document.documentRefs;
```

A code list set without a `referenceSet` is a **code list set meta document**.

## Shared document properties

Both document types derive their common behavior from the document base implementation.

Common document-level information includes:

```ts
document.comments;
document.annotation;
document.identification;
```

## Clear a document

The document model supports clearing data while retaining the document instance.

Use the document-specific clearing API when you want to reuse an existing instance rather than construct a new one.

The distinction between clearing the complete document and clearing only its content is useful when generating metadata-only variants.

## OpenCodeList version

Every serialized OpenCodeList document contains:

```json
{
  "$opencodelist": "0.4.0"
}
```

The patch part is not treated as a separate feature level. A library supporting OpenCodeList 0.4 should work with the complete `0.4.*` family.
