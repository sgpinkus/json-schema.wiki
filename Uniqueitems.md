## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

If the value of this keyword is boolean value <tt>false</tt>, validation of the instance always succeeds.

If the value of this keyword is boolean value <tt>true</tt>, then the array instance is valid if and only if all of its elements are unique. In other words, no two elements of the array instance should be equal to one another.

### Definition of equality

Two JSON values are considered equal if and only if:

* both are null; or
* both are of type boolean, number or string and have the same value; or
* both are arrays, and:
    * have the same number of elements, and
    * elements of both arrays, at the same position, are equal according to this definition; or
* both are objects, and:
    * have the same set of members (keys), and
    * member values of both objects, for the same member, are equal according to this definition.

Phew.

## Valid values

The value of the <tt>uniqueItems</tt> keyword MUST be a boolean.

## Example

Given this schema:

```json
{
    "uniqueItems": true
}
```

the following instances are valid:

* <tt>[]</tt>;
* <tt>[ 1, 2 ]</tt>;
* <tt>[ 1, "1" ]</tt>;

and the following instances are invalid:

* <tt>[ 0, 1, 1 ]</tt>;
* <tt>[ null, null ]</tt>;
* <tt>[ { "a": "b", "c": "d"}, { "c": "d", "a": "b" } ]</tt> (the order of properties does not matter).
