# Metadata and Annotations

OpenCodeList documents contain structured identification metadata and optional annotations.

## Identification

The `identification` object contains the general metadata for a document.

Important properties include:

```ts
document.identification.shortName;
document.identification.longName;
document.identification.description;
document.identification.language;
document.identification.version;
document.identification.publisher;
document.identification.publishedAt;
document.identification.validFrom;
document.identification.validTo;
document.identification.canonicalUri;
document.identification.canonicalVersionUri;
document.identification.locationUrls;
document.identification.alternateLanguageLocations;
document.identification.alternateFormatLocations;
```

The OpenCodeList specification requires:

+ `shortName`
+ `canonicalUri`
+ `canonicalVersionUri`

## Language

`identification.language` defines the default BCP 47 language tag for the document content.

```ts
document.identification.language = "en";
```

Columns can override this default for their own content, and localized string values identify their language directly by BCP 47 tags.

## Publisher

Publisher information includes properties such as:

```ts
document.identification.publisher.shortName;
document.identification.publisher.longName;
document.identification.publisher.url;
```

A publisher can also have a general identifier.

## Location URLs

A document can specify retrieval locations:

```ts
document.identification.locationUrls;
```

Alternative languages can be described with localized URIs, and alternative representations can be described with MIME-typed URIs.

## Annotations

Annotations are intended for supplementary information and can contain human-readable descriptions and machine-readable application information.

The OpenCodeList annotation model allows:

+ formatted descriptions
+ application-specific JSON data

Description formats include:

+ `text`
+ `markdown`
+ `html`
+ `xml`

## Custom extensions

OpenCodeList permits custom extension properties on selected metadata objects. Extension property names must start with `x-`.

Example JSON:

```json
{
  "shortName": "Example",
  "canonicalUri": "urn:example",
  "canonicalVersionUri": "urn:example:1",
  "x-external-id": 1234
}
```

Extension values may contain any valid JSON value.
