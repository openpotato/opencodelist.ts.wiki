# Columns

A code list defines its structure through a collection of columns.

The TypeScript library provides a dedicated class for each OpenCodeList column type.

## Column types

OpenCodeList type | TypeScript model
----------------- | ----------------
`string`          | `StringColumn`
`enum`            | `EnumColumn`
`enum-set`        | `EnumSetColumn`
`integer`         | `IntegerColumn`
`number`          | `NumberColumn`
`boolean`         | `BooleanColumn`
`date`            | `DateOnlyColumn`
`time`            | `TimeOnlyColumn`
`date-time`       | `DateTimeColumn`
`document`        | `JsonColumn`

Import model classes from the model subpath:

```ts
import {
  StringColumn,
  IntegerColumn,
  DateOnlyColumn
} from "@stuebersystems/opencodelist-ts/models";
```

## Common column properties

All column types share common properties:

```ts
column.id;
column.name;
column.description;
column.nullable;
column.optional;
```

`id`, `name`, and the concrete column type are part of the column definition.

`nullable` controls whether a row value may be `null`.

`optional` controls whether the column may be omitted from a row.

## String columns

String columns can define additional constraints:

```ts
const column = new StringColumn();

column.id = "name";
column.name = "Name";
column.minLength = 1;
column.maxLength = 200;
column.pattern = "^[A-Z]";
column.language = "en";
```

String values may be ordinary strings or localized string objects.

Example JSON value:

```json
"Germany"
```

Localized value:

```json
{
  "de": "Deutschland",
  "en": "Germany",
  "fr": "Allemagne"
}
```

## Enumeration columns

An `EnumColumn` restricts the value to one of its declared members.

```ts
const column = new EnumColumn();

column.id = "status";
column.name = "Status";
```

Enumeration members contain a string value and may have a localized description.

An `EnumSetColumn` represents a set of enumeration values as a JSON array.

## Numeric columns

`IntegerColumn` represents integral JSON numbers and supports minimum and maximum values.

`NumberColumn` represents general JSON numbers and supports inclusive and exclusive bounds.

## Date and time columns

`DateOnlyColumn` maps OpenCodeList `date`.

`TimeOnlyColumn` maps OpenCodeList `time`, which represents a local time without a date or UTC offset.

Examples:

```text
13:45:00
13:45:00.1234567
```

`DateTimeColumn` maps OpenCodeList `date-time`, including a UTC offset.

## Document columns

`JsonColumn` represents embedded JSON content.

The column may reference an external JSON Schema through its schema location property.

## Column collection

Columns are held by the document's column collection:

```ts
document.columns;
```

The collection provides ID-based lookup and management in addition to normal collection behavior.

Column IDs must be unique within a code list.
