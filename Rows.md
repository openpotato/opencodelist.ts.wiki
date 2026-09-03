# Rows

Rows contain the actual data of a `CodeListDocument`.

Each row maps column IDs to values.

## Row collection

Rows are available through:

```ts
document.rows;
```

Each row corresponds to a JSON object in the OpenCodeList `dataSet.rows` array.

## Set values

A row value is associated with a column.

Conceptually:

```ts
const row = new Row();

// Set values for the corresponding columns.
```

The supported JSON value depends on the column type.

Column type | Row value
----------- | ---------
`string`    | string or localized string object
`enum`      | string 
`enum-set`  | string array 
`integer`   | integer number
`number`    | number
`boolean`   | boolean 
`date`      | date string
`time`      | local-time string
`date-time` | date-time string 
`document`  | JSON object or array 

## Optional columns

For every column with:

```ts
column.optional = false;
```

the corresponding row property is required by the OpenCodeList semantics.

If:

```ts
column.optional = true;
```

the row may omit the value.

## Nullable columns

`optional` and `nullable` describe different things.

```ts
column.optional = true;
```

means the property itself may be absent.

```ts
column.nullable = true;
```

means the property may be present with a JSON `null` value.

## Unknown columns

A row must not contain properties that do not correspond to a defined column ID.

## Localized string values

A string column may contain a localized value:

```json
{
  "code": "DE",
  "name": {
    "de": "Deutschland",
    "en": "Germany"
  }
}
```

In that case, each property name of the localized value is a BCP 47 language tag.

## Enum sets

An `enum-set` value is represented as an array:

```json
{
  "roles": [
    "teacher",
    "administrator"
  ]
}
```

Every value must correspond to a member declared by the matching `EnumSetColumn`.

## Keys and uniqueness

Rows are also subject to key constraints. For each declared key, the combination of values in its referenced columns must be unique across all rows.

See [[Keys and Foreign Keys]].
