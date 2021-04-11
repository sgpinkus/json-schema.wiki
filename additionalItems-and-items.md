## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This proposal was incorporated into Draft 04

----

## Description

The validity of an array instance with regards to these keywords is determined as follows:

* if <tt>items</tt> is not present, or its value is an object, validation of the instance always succeeds, regardless of the value of <tt>additionalItems</tt>;
* if the value of <tt>additionalItems</tt> is boolean value <tt>true</tt> or an object, validation of the instance always succeeds;
* if the value of <tt>additionalItems</tt> is boolean value <tt>false</tt> and the value of <tt>items</tt> is an array (which is must be at this point, see below), the instance is valid if and only if its number of elements is less than, or equal to, the number of elements in the array value of <tt>items</tt>.

## Valid values

The value of <tt>additionalItems</tt> MUST be either a boolean or an object. If it is an object, this object MUST be a valid JSON Schema. Boolean value <tt>true</tt> MAY be considered equivalent to an empty schema.

The <tt>item</tt> keyword's value MUST be either an object or an array.

If it is an object, this object MUST be a valid JSON Schema.

If it is an array, elements of this array MUST be objects, and each of these objects MUST be a valid JSON Schema.

## Example

This example covers the case where <tt>additionalItems</tt> is <tt>false</tt> and <tt>items</tt> is an array of schemas, since this is the only case where validation of an array instance may fail.

Given this schema:

```json
{
    "items": [ {}, {}, {} ],
    "additionalItems": false
}
```

the following instances are valid:

* <tt>[ 1, 2, 3 ]</tt>;
* <tt>[ { "gloubi": "boulga" }, null ]</tt>;
* <tt>[]</tt>;

the following instances are invalid:

* <tt>[ "this", "array", "has", "too", "many", "elements" ]</tt>;
* <tt>[ 1, 2, 3, 4 ]</tt>;
* <tt>[ true, false, null, [ "a", "b", 32 ] ]</tt>.
