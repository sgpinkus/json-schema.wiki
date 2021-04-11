## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A string instance is valid against <tt>minLength</tt> if and only if its length is greater than, or equal to, this keyword's value.

The length of a string instance is defined as the number of its characters as per the JSON RFC.

## Valid values

The value of <tt>minLength</tt> MUST be an integer. This integer MUST be greater than, or equal, to <tt>0</tt>.

## Example

Given this schema:

```json
{
    "minLength": 16
}
```

the following instances are valid:

* <tt>"abcdefghijklmnop"</tt>;
* <tt>"that is long enough"</tt>;
* <tt>"Mémé a été poussée dans les orties"</tt>;

the following instances are invalid:

* <tt>"hello world"</tt>;
* <tt>"too short, mate"</tt>.
