## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This algorithm was included in Draft 04.  Adding the more verbose wording to the web site is tracked at https://github.com/json-schema-org/json-schema-org.github.io/issues/25

----

## Implied keywords

For one object member, the set of schemas which the associated value must be valid against depends on the member itself and the following keywords:

* <tt>properties</tt>,
* <tt>patternProperties</tt>,
* <tt>additionalProperties</tt>.

**NOTE:** the default value for these keywords is an empty object (which MUST be considered as an empty schema for <tt>additionalProperties</tt>).

**NOTE 2:** in the text below, the following terminology will be used:

* the _member_ is the object instance member's name;
* the _value_ is the value associated with that member.

## Algorithm

We start with an empty set of schemas, which we will call <tt>s</tt>.

### Schemas from <tt>properties</tt>

If one member of the <tt>properties</tt> keyword value has the same value than the target member, the corresponding value of <tt>properties</tt> is added to <tt>s</tt>.

### Schemas from <tt>patternProperties</tt>

For the recall: members of <tt>patternProperties</tt> are ECMA 262 regular expressions (see [pattern](pattern)). For convenience, these members will be referred to as _regexes_ from now on.

For each regex, if it matches the target member successfully, then the value associated to that regex is _also_ added to <tt>s</tt>.

**This means that several schemas may be added to the set at this step!**

### <tt>additionalProperties</tt>

At this stage, the value of <tt>additionalProperties</tt> is added to the set **if and only <tt>s</tt> was previously empty**.

## Example

(note: the set <tt>s</tt> above will be materialized as a JSON array in this section)

Consider this schema:

```json
{
    "type": "object",
    "properties": {
        "p1": { "type": "string" }
    },
    "patternProperties": {
        "p": { "minLength": 10 },
        "1": { "format": "host-name" }
    },
    "additionalProperties": {
        "disallow": "boolean"
    }
}
```

And this object instance:

```json
{
    "p1": "json-schema.org",
    "p2": "slippery slope",
    "x": null
}
```

### For member <tt>p1</tt>

* <tt>properties</tt> in the schema has a member by the same name. The associated schema is therefore added to the set which is now:

```json
[ { "type": "string" } ]
```

* both regexes in <tt>patternProperties</tt> successfully match <tt>p1</tt>, so schemas associated with _both_ of these regexes are added to the set, which is now:

```json
[ { "type": "string" }, { "minLength": 10 }, { "format": "host-name" } ]
```

* the set is not empty at this point, therefore we don't need to add the schema associated with <tt>additionalProperties</tt>. The final set of schemas which the value must validate against is therefore:

```json
[ { "type": "string" }, { "minLength": 10 }, { "format": "host-name" } ]
```

### For member <tt>p2</tt>

* there is no member by the same name in <tt>properties</tt>. At this step, the set is therefore empty:

```json
[]
```

* regex <tt>p</tt> matches <tt>p2</tt> successfully, not regex <tt>1</tt>. The schema associated with regex <tt>p</tt> is therefore added to the set:

```json
[ { "minLength": 10 } ]
```

* as in the previous example, as the set is not empty at this point, <tt>additionalProperties</tt> needs not be considered; the final set of schemas which the value must validate against is therefore:

```json
[ { "minLength": 10 } ]
```

### For member <tt>x</tt>

* there is no member by the same name in <tt>properties</tt>. At this step, the set is therefore empty:

```json
[]
```

* none of the regexes in <tt>patternProperties</tt> match <tt>x</tt> successfully. The set is _still_ empty:

```json
[]
```

* the set being empty at this point, this time, the schema associated with <tt>additionalProperties</tt> must be added; the final set of schemas which the value must validate against is therefore:

```json
[ { "disallow": "boolean" } ]
```
