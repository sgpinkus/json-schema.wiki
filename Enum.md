## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** The `enum` feature was included in Draft 04 (if not earlier).

----

## Description

An instance will be valid with regards to this keyword if and only if it is _exactly equal_ to one of the elements in this keyword's value.

For a definition of JSON value equality, see [uniqueItems](uniqueItems).

## Valid values

The value for this keyword MUST be an array. This array MUST have at least one element.

No conditions are imposed on the elements of the array.

## Example

Given the following schema:

```json
{
    "enum": [ true, 31.4, "hello world", [ 1, 2, 3, { "a", "b" } ], null, { "x": [ 31.5, 3, 0 ] } ]
}
```

the following instances are valid:

* <tt>null</tt>;
* <tt>{ "x": [ 31.5, 3, 0 ] }</tt>;
* <tt>"hello world"</tt>;

the following instances are invalid:

* <tt>[ null ]</tt>;
* <tt>{ "x": [ 31.5, 3, 0.0 ] }</tt> (it _is_ invalid: even though <tt>0</tt> and <tt>0.0</tt> are equal mathematically speaking, their JSON representation differs);
* <tt>"hello, world"</tt>;
* <tt>[ 1, 3, 2, { "a", "b" } ]</tt> (array equality dictates that elements be equal at their respective positions).