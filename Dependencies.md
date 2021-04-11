## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This proposal with this or very similar language was included in Draft 04

----

## Description

An object instance is valid against this keyword if it satisfies both _property dependencies_ (if any) and _schema dependencies_ (if any), see below.

## Valid values

The value of this keyword MUST be an object. A member's value for this object MUST be either a string, an array or an object.

If the value is an array, then elements of this array MUST be string values.

If the value is an object, then this object MUST be a valid JSON Schema.

## Validation process

### Property dependencies

If a member's value of the <tt>dependencies</tt> keyword is either a string or an array of strings, then this is a property dependency. Example:

```json
{
    "dependencies": {
        "a": "b",
        "c": [ "d", "e" ]
    }
}
```

In the example schema above:

* if the instance to validate has a member named <tt>"a"</tt>, then it MUST also have a member named <tt>"b"</tt> in order to be valid;
* if it has a member named <tt>"c"</tt>, then it MUST also have members named <tt>"d"</tt> and <tt>"e"</tt> in order to be valid.

This instance, for example, is valid:

```json
{
    "a": true,
    "b": null
}
```

but this one is not:

```json
{
    "c": false,
    "d": 31
}
```

since the required property <tt>"e"</tt> is missing.

### Schema dependencies

If a member's value of the <tt>dependencies</tt> keyword is an object, therefore a JSON Schema, this is a schema dependency. Example:

```json
{
    "dependencies": {
        "a": {
            "properties": {
                "x": { "type": "integer" }
            }
        }
    }
}
```

In the example schema above, if the instance to validate has a member named <tt>"a"</tt>, then the instance MUST also be valid against the associated schema (the member's value).

**Note that it is the INSTANCE ITSELF which must be valid against the schema, NOT the instance member's value (ie, not the value of <tt>"a"</tt> in this example).**

With the schema above, the following instance is valid:

```json
{
    "a": "whatever",
    "x": 131
}
```

while the following is not:

```json
{
    "a": true,
    "x": 1.1
}
```

since <tt>"x"</tt> is not an integer.
