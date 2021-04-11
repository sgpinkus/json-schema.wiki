## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This proposal was incorporated into Draft 04

----

## Description

The validity of an object instance with regards to this keyword depends on its value:

* if it is boolean <tt>true</tt> or an object, then validation of the instance always succeeds;
* if it is boolean <tt>false</tt>, then the members (keys) of both <tt>properties</tt> and <tt>patternProperties</tt> must be considered, see below.

## Valid values

The value for <tt>additionalProperties</tt> MUST be a boolean or an object. If it is an object, then this object MUST be a valid JSON Schema.

Boolean value <tt>true</tt> MAY be considered the same as an empty schema.

## Determining validation success if <tt>additionalProperties</tt> has boolean value <tt>false</tt>

### Sample algorithm

This is an example algorithm to determine if the instance is valid:

* construct the following sets:
    * <tt>s</tt>: the set of members of the instance to validate;
    * <tt>p</tt>: the set of members of the <tt>properties</tt> keyword value (if any);
    * <tt>pp</tt>: the set of members of the <tt>patternProperties</tt> keyword value (if any);
* remove from <tt>s</tt> all values in <tt>p</tt>;
* for each value in <tt>pp</tt> (which is an ECMA 262 regular expression, see [pattern](pattern)):
    * grab a value of <tt>s</tt>;
    * try and match it against the regular expression: if it matches, remove it from <tt>s</tt>;
* the instance is valid if and only if, at this stage, <tt>s</tt> is _empty_.

### Example

Consider the following schema (note: the regular expression <tt>\\d</tt> matches a single digit):

```json
{
    "properties": {
        "p1": {}
    },
    "patternProperties": {
        "p": {},
        "\\\\d": {}
    }
}
```

and the following instance to validate:

```json
{
    "p1": true,
    "p2": null,
    "a32&o": "foobar",
    "": "yep, that's a valid member name",
    "finance": "sucks",
    "apple": "victim"
}
```

The three sets as described by the algorithm above are:

* <tt>s</tt>: <tt>{ "p1", "p2", "a32&o", "", "finance", "apple" }</tt>;
* <tt>p</tt>: <tt>{ "p1" }</tt>;
* <tt>pp</tt>: <tt>{ "p", "\\\\d" }.

After the first step of the algorithm, <tt>"p1"</tt> is removed from <tt>s</tt>, which is now:

<tt>{ "p2", "a32&o", "", "finance", "apple" }</tt>

For the second step:

* <tt>"p"</tt> matches <tt>"p2"</tt>;
* <tt>"\\\\d"</tt> matches <tt>"a32&o"</tt>;
* <tt>"p"</tt> matches <tt>"apple"</tt>.

Which means <tt>s</tt> is left with the following values:

<tt>{ "", "finance" }</tt>

It is therefore nonempty, which means validation **fails**.
