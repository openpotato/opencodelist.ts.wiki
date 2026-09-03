# Package Exports

**opencodelist-ts** is split into several public entry points.

This allows consumers to import the API at the level that best matches their use case.

## Main package

```ts
import {
  CodeListDocument,
  CodeListSetDocument,
  DocumentLoader
} from "@stuebersystems/opencodelist-ts";
```

Use the main package for the document-level API.

## Models

Model classes are also exposed through:

```ts
import {
  Column,
  StringColumn,
  IntegerColumn,
  NumberColumn,
  BooleanColumn,
  DateOnlyColumn,
  TimeOnlyColumn,
  DateTimeColumn,
  JsonColumn,
  EnumColumn,
  EnumSetColumn,
  Key,
  ForeignKey,
  Row
} from "@stuebersystems/opencodelist-ts/models";
```

This entry point is useful when constructing or manipulating document models directly.

## Dictionaries

Constants used by the OpenCodeList implementation are exposed separately:

```ts
import {
  PropertyNames,
  TypeConsts
} from "@stuebersystems/opencodelist-ts/dictionaries";
```

Application code normally does not need these constants unless it is implementing lower-level OpenCodeList processing.

## ESM and CommonJS

The package ships both ESM and CommonJS builds together with TypeScript declarations.

ESM:

```ts
import {
  CodeListDocument
} from "@stuebersystems/opencodelist-ts";
```

CommonJS consumers can use the corresponding package entry point through `require`.
