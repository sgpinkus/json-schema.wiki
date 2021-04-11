## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

An instance is valid with regards to this keyword if and only if:

* its type is one of the primitive types specified by this keyword, if any (see <a href="https://github.com/json-schema/json-schema/wiki/Validation-keywords">here</a> for a list); or
* it is valid against at least one of the schemas specified by this keyword, if any.

## Valid values

The value of this keyword MUST be either a string or an array.

If it is a string, then its value MUST be one of the seven primitive types defined by the draft (see above); in addition, value <tt>any</tt> denotes the whole set of primitive types. Note that <tt>number</tt> includes <tt>integer</tt>.

If it is an array, then this array MUST have at least one element; elements of the array MUST be either strings or objects; if the element is a string, it MUST comply to the rules described in the previous paragraph; if it is an object, this object MUST be a valid JSON Schema.

## Example

Given this schema:

```json
{
    "type": [ "string", "null", { "type": "integer", "minimum": 8 } ]
}
```

the following instances are valid:

* <tt>""</tt>;
* <tt>null</tt>;
* <tt>64</tt>;

the following instances are not valid:

* <tt>1</tt>;
* <tt>false</tt>;
* <tt>[]</tt>.
