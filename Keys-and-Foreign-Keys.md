# Keys and Foreign Keys

OpenCodeList supports unique keys within a code list and foreign keys referencing external code lists.

## Keys

A key identifies one column or a combination of columns whose values must be unique.

```ts
import {
  Key
} from "@stuebersystems/opencodelist-ts/models";

const key = new Key();

key.id = "codeKey";
key.columnIds = ["code"];
```

A composite key references several columns:

```ts
key.columnIds = [
  "country",
  "language"
];
```

The combination of values must be unique for every row.

## Key columns

A column that participates in a key must be required and non-nullable.

Conceptually:

```ts
column.optional = false;
column.nullable = false;
```

This ensures that every row has a concrete value for every key component.

## Key collection

Keys are available through:

```ts
document.keys;
```

Key IDs must be unique within the code list.

## Default key

A code list may designate one of its keys as the preferred/default key.

```ts
document.defaultKey;
```

The referenced key must exist in the document's key collection.

## Foreign keys

A foreign key references a key in an external code list.

```ts
import {
  ForeignKey
} from "@stuebersystems/opencodelist-ts/models";
```

A foreign key contains:

+ its own ID
+ one or more local column IDs
+ a reference to an external code list and key

Example OpenCodeList JSON:

```json
{
  "id": "countryRef",
  "columnIds": [
    "countryCode"
  ],
  "keyRef": {
    "codeListRef": {
      "canonicalUri": "urn:example:countries"
    },
    "keyId": "codeKey"
  }
}
```

## Composite foreign keys

A foreign key can contain several local columns.

The number and order of the local columns must correspond to the number and order of columns in the referenced external key.

The corresponding column types must also match.

## Foreign key collection

Foreign keys are available through:

```ts
document.foreignKeys;
```

The object model represents the foreign-key definition only. Resolving and loading the referenced external document is a separate application concern.
