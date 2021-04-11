## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

An array instance is valid with regards to this keyword if and only if its number of elements is greater than, or equal to, this keyword's value.

## Valid values

The value of <tt>minItems</tt> MUST be an integer. This integer MUST be greater than, or equal to, <tt>0</tt>.

## Examples

Given this schema:

```json
{
    "minItems": 3
}
```

the following instances are valid:

* <tt>[ 1, 2, 3, 4 ]</tt>;
* <tt>[ 1, 2, 3 ]</tt>;

the following instances are invalid:

* <tt>[ "no", "dice" ]</tt>;
* <tt>[ { "a": "b", "c": "d", "x": true }, [ 1, 2, 3, 4, 5 ] ]</tt>.
