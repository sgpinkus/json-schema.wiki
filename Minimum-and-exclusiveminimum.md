## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A numeric instance is valid with regards to <tt>minimum</tt> if it is greater than, or equal to, this keyword's value. If <tt>exclusiveMinimum</tt> is also present and its value is boolean value <tt>true</tt>, then the numeric instance must be _strictly greater_ than the value in <tt>minimum</tt>.

## Valid values

The value of <tt>minimum</tt> MUST be a number. The value of <tt>exclusiveMinimum</tt> MUST be a boolean.

If <tt>exclusiveMinimum</tt> is present, then <tt>minimum</tt> MUST be present.

If <tt>minimum</tt> is present but not <tt>exclusiveMinimum</tt>, it MAY be considered that the <tt>exclusiveMinimum</tt> keyword value is boolean <tt>false</tt>.

## Examples

Against this schema:

```json
{
    "minimum": 4,
    "exclusiveMinimum": true
}
```

the following instances are valid:

* <tt>4.00000000000000000000000000000000000000000000000000000000000000000000000000000000000001</tt>;
* <tt>5</tt>.

the following instances are invalid:

* <tt>4</tt>;
* <tt>3.99999999999999999999999999999999999999999999999999999999999999999999999999999999999999999</tt>;
* <tt>-642.14</tt>.
