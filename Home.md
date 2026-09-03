# OpenCodeList TypeScript

`@openpotato/opencodelist-ts` is the official TypeScript library for parsing, building, modifying, and serializing [OpenCodeList](https://openpotato.github.io/opencodelist/en/) documents.

The library provides an object model for both OpenCodeList document types:

+ **Code list documents** containing metadata, column definitions, keys, foreign keys, and data rows.
+ **Code list set documents** containing metadata and references to external code lists or code list sets.

The package targets modern Node.js environments and ships JavaScript bundles together with TypeScript declarations.

## Installation

Install the package from npm:

```bash
npm install @openpotato/opencodelist-ts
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
} from "@openpotato/opencodelist-ts/models";
```

```ts
import {
  PropertyNames,
  TypeConsts
} from "@openpotato/opencodelist-ts/dictionaries";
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

+ [OpenCodeList.NET on NuGet](https://www.nuget.org/packages/OpenCodeList.Net/)
+ [Changelog](https://github.com/openpotato/opencodelist.net/blob/develop/CHANGELOG.md)
