## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

An instance is valid with regards to this keyword if and only if it is valid against this keyword value's schema or schemas.

## Valid values

The value of this keyword MUST be an object or an array.

If it is an object, then this object MUST be a valid JSON Schema.

If it is an array, then each member of this array MUST be an object, and this object MUST be a valid JSON Schema.


## Example

Given this schema:

```json
{
    "extends": [
        { "type": "integer" },
        { "divisibleBy": 3 }
    ]
}
```

then the following instance is valid:

```json
33
```

but the following is not:

```json
22
```

since it is only valid against the first schema.
