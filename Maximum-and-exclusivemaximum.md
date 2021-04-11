## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A numeric instance is valid with regards to <tt>maximum</tt> if it is lower than, or equal to, this keyword's value. If <tt>exclusiveMaximum</tt> is also present and its value is boolean value <tt>true</tt>, then the numeric instance must be _strictly lower_ than the value in <tt>maximum</tt>.

## Valid values

The value of <tt>maximum</tt> MUST be a number. The value of <tt>exclusiveMaximum</tt> MUST be a boolean.

If <tt>exclusiveMaximum</tt> is present, then <tt>maximum</tt> MUST be present.

If <tt>maximum</tt> is present but not <tt>exclusiveMaximum</tt>, it MAY be considered that the <tt>exclusiveMaximum</tt> keyword value is boolean <tt>false</tt>.

## Examples

Against this schema:

```json
{
    "maximum": 4,
    "exclusiveMaximum": true
}
```

the following instances are valid:

* <tt>3.99999999999999999999999999999999999999999999999999999999999999999999999999999999999999999</tt>;
* <tt>-642.14</tt>;

the following instances are invalid:

* <tt>4</tt>;
* <tt>4.00000000000000000000000000000000000000000000000000000000000000000000000000000000000001</tt>;
* <tt>5</tt>.
