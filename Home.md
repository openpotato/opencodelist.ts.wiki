## Introduction

**OpenCodeList.Ts** is a TypeScript library for parsing, building, modifying, and serializing [OpenCodeList](https://openpotato.github.io/opencodelist/en/) documents.

The library provides an object model for both OpenCodeList document types:

+ **Code list documents** containing metadata, column definitions, keys, foreign keys, and data rows.
+ **Code list set documents** containing metadata and references to external code lists or code list sets.

The package targets modern Node.js environments and ships JavaScript bundles together with TypeScript declarations.

## Installation

Install the package from npm:

```bash
npm install @stuebersystems/opencodelist-ts
```

## Quick Start

### Imports

Most applications can import the public API directly from the package root:

```ts
import {
  CodeListDocument,
  CodeListSetDocument,
  DocumentLoader
} from "@stuebersystems/opencodelist-ts";
```

### Load an existing document

Use `DocumentLoader` when the JSON input may contain either a code list document or a code list set document.

```ts
const document = await DocumentLoader.load("countries.json");
```

If the document type is already known, use the corresponding document class.

```ts
const document = await CodeListDocument.load("countries.json");
```

or:

```ts
const document = await CodeListSetDocument.load("catalog.json");
```

### Build a code list

A code list document contains metadata, columns, keys, optional foreign keys, and rows.

Conceptually:

```ts
const document = new CodeListDocument();

// Configure identification metadata.
// Add columns.
// Add one or more keys.
// Add rows.

await document.save("countries.json");
```

The model collections are available directly from the document and are described in the following pages:

+ [[Columns]]
+ [[Keys and Foreign Keys]]
+ [[Rows]]

### Work with the object model

The TypeScript API uses model classes rather than exposing raw JSON objects as its primary abstraction.

For example:

```ts
import {
  StringColumn
} from "@stuebersystems/opencodelist-ts/models";

const column = new StringColumn();
column.id = "code";
column.name = "Code";
```

The actual JSON representation is produced when the document is serialized.

### Save a document

Save to a file:

```ts
await document.save("countries.json");
```

For metadata-only output, use the corresponding meta-only serialization functionality exposed by the document API.

See [[Loading and Saving]] for more details.

### Error handling

Malformed input or an unsupported OpenCodeList document structure results in a parser error.

```ts
try {
  const document = await CodeListDocument.load("countries.json");
} catch (error) {
  console.error(error);
}
```

## Wiki contents

+ [[Documents]]
+ [[Loading and Saving]]
+ [[Metadata and Annotations]]
+ [[Columns]]
+ [[Rows]]
+ [[Keys and Foreign Keys]]
+ [[Code List Sets]]
+ [[Package Exports]]

## Standards

+ [OpenCodeList specification](https://openpotato.github.io/opencodelist/en/)

## Related projects

+ [opencodelist-ts on npm](https://www.npmjs.com/package/@stuebersystems/opencodelist-ts)
+ [Changelog](https://github.com/openpotato/opencodelist.ts/blob/develop/CHANGELOG.md)
