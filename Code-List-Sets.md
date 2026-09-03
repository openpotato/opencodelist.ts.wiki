# Code List Sets

A `CodeListSetDocument` is an OpenCodeList document that contains references to external code lists or other code list sets.

This makes it possible to build catalogs, indexes, hierarchies, or collections of code list versions.

## Create a document

```ts
import {
  CodeListSetDocument
} from "@stuebersystems/opencodelist-ts";

const document = new CodeListSetDocument();
```

Set the document identification metadata in the same way as for a normal code list.

```ts
document.identification.shortName = "MyCatalog";
document.identification.canonicalUri = "urn:example:catalog";
document.identification.canonicalVersionUri = "urn:example:catalog:2026";
```

## References

Document references are held by:

```ts
document.documentRefs;
```

The model distinguishes references to code lists and references to code list sets.

Import them from the model subpath:

```ts
import {
  CodeListDocumentRef,
  CodeListSetDocumentRef
} from "@stuebersystems/opencodelist-ts/models";
```

## Code list reference

A code list reference identifies an external code list.

Important properties include:

```ts
reference.canonicalUri;
reference.canonicalVersionUri;
reference.locationUrls;
reference.annotation;
```

`canonicalUri` identifies the code list independently of its version.

`canonicalVersionUri` identifies a particular version.

`locationUrls` can provide one or more retrieval locations.

## Code list set reference

A code list set reference works the same way but points to another code list set.

This allows nested catalogs and hierarchies.

## Meta documents

If a `CodeListSetDocument` is serialized without its `referenceSet`, the result is a code list set meta document.

That is useful when only the catalog metadata should be exchanged.
