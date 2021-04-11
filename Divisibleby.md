## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A numeric instance is valid against <tt>divisibleBy</tt> if and only if the remainder of the division of the instance by this keyword's value is 0.

## Allowed values

The value of <tt>divisibleBy</tt> MUST be a number. What is more, that number MUST be strictly greater than 0.

## Example

Against this schema:

```json
{
    "divisibleBy": 5.4
}
```

the following instances are valid:

* <tt>0</tt>;
* <tt>10.8</tt>;
* <tt>5.4</tt>;
* <tt>-5.4</tt>;
* <tt>108000000000000540</tt>.

The following instances are invalid:

* <tt>10.80000000000000000000000000000000000000001</tt>;
* <tt>5.5</tt>.
