## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This proposal was incorporated in Draft 04.

----

## Purpose

Those four keywords intend to bring logical processing primitives to JSON Schema validation. They would allow to get rid of:

* schemas in <tt>type</tt>;
* the <tt>disallow</tt> keyword;
* the <tt>extends</tt> keyword.

## <tt>anyOf</tt>

### Description

An instance is valid against this keyword if and only if it is valid against at least one schema in this keyword's value.

### Valid values

The value of this keyword MUST be an array. This array MUST have at least one element.

Each element of this array MUST be an object, and each object MUST be a valid JSON Schema.

## <tt>allOf</tt>

### Description

An instance is valid against this keyword if and only if it is valid against all the schemas in this keyword's value.

### Valid values

The value of this keyword MUST be an array. This array MUST have at least one element.

Each element of this array MUST be an object, and each object MUST be a valid JSON Schema.

## <tt>oneOf</tt>

### Description

An instance is valid against this keyword if and only if it is valid against _exactly one_ schema in this keyword's value.

### Valid values

The value of this keyword MUST be an array. This array MUST have at least one element.

Each element of this array MUST be an object, and each object MUST be a valid JSON Schema.

## <tt>not</tt>

### Description

An instance is valid against this keyword if and only if it fails to validate against this keyword's value.

### Valid values

The value of this keyword MUST be an object. This object MUST be a valid JSON Schema.

## Examples

### Replacing schemas in <tt>type</tt>

Before:

```json
{
    "type": [ "string", "boolean", { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "anyOf": [
        { "type": [ "string", "boolean" ] },
        { "schema1": "here" },
        { "schema2": "here" }
    ]
}
```

### Replacing schemas in <tt>disallow</tt>

Before:

```json
{
    "disallow": [ "string", "boolean", { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "not": {
        "anyOf": [
            { "type": [ "string", "boolean" ] },
            { "schema1": "here" },
            { "schema2": "here" }
        ]
    }
}
```

### Replacing <tt>extends</tt>

Before:

```json
{
    "keyword": "here",
    "extends": [ { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "allOf": [
        { "keyword": "here" },
        { "schema1": "here" },
        { "schema2": "here" }
    ]
}
```

### What <tt>oneOf</tt> can do

```json
{
    "oneOf": [
        { "schema1": "here" },
        { "schema2": "here" },
        { "etc": "etc" }
    ]
}
```

That is, the instance is valid if and only if it matches _exactly one_ schema among all listed schemas.

Draft v3 has no mechanism for that, or not as terse. 
