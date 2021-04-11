## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A string instance is valid against <tt>maxLength</tt> if and only if its length is lower than, or equal to, this keyword's value.

The length of a string instance is defined as the number of its characters as per the JSON RFC.

## Valid values

The value of <tt>maxLength</tt> MUST be an integer. This integer MUST be greater than, or equal, to <tt>0</tt>.

## Example

Given this schema:

```json
{
    "maxLength": 4
}
```

the following instances are valid:

* <tt>"abcd"</tt>;
* <tt>""</tt>;
* <tt>"Mémé"</tt>;

the following instances are invalid:

* <tt>"hello world"</tt>;
* <tt>"too long for you"</tt>.
