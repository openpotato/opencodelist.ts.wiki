# OpenCodeList TypeScript

`@stuebersystems/opencodelist-ts` is the official TypeScript library for parsing, building, modifying, and serializing [OpenCodeList](https://openpotato.github.io/opencodelist/en/) documents.

The library provides an object model for both OpenCodeList document types:

+ **Code list documents** containing metadata, column definitions, keys, foreign keys, and data rows.
+ **Code list set documents** containing metadata and references to external code lists or code list sets.

The package targets modern Node.js environments and ships JavaScript bundles together with TypeScript declarations.

## Installation

Install the package from npm:

```bash
npm install @stuebersystems/opencodelist-ts
```

Then import the APIs you need:

```ts
import {
  CodeListDocument,
  CodeListSetDocument,
  CodeListLoader
} from "@openpotato/opencodelist-ts";
```

The package also provides dedicated subpath exports:

```ts
import {
  Column,
  StringColumn,
  IntegerColumn,
  Row
} from "@stuebersystems/opencodelist-ts/models";
```

```ts
import {
  PropertyNames,
  TypeConsts
} from "@stuebersystems/opencodelist-ts/dictionaries";
```

## Wiki contents

+ [[Getting Started]]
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
