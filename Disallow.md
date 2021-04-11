## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This Draft 03 feature was intentionally removed in Draft 04.  The functionality is now addressed with the `not` keyword.

----

## Description

An instance is valid against this keyword if an only if:

* its type is NOT one of the primitive types specified by this keyword, if any; or
* it does not validate against any of the schemas specified by this keyword, if any.

In this sense, it is the exact opposite of the [type](type) keyword.

## Valid values

See [type](type).

## Example

Given this schema:

```json
{
    "disallow": [ "boolean", "number", { "type": "string", "format": "email" } ]
}
```

the following instances are valid:

* <tt>null</tt>;
* <tt>"@foo"</tt>;
* <tt>{ "a": "b" }</tt>;

the following instances are invalid:

* <tt>4</tt> (remember: <tt>number</tt> includes <tt>integer</tt>);
* <tt>"foo"</tt> (emails are not required to have a domain part as per the RFC);
* <tt>true</tt>.

## Concerns

 * How is this different from the existing `not`?
 * The syntax `"disallow": [ "boolean", ... ]` is deviant from the existing `{"type": "boolean" }`