## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

The <tt>format</tt> keyword value is a string which is called a _format attribute_. This format attribute only applies to a certain set of primitive types as defined by JSON Schema (see <a href="https://github.com/json-schema/json-schema/wiki/validation%20keywords">here</a>).

If the type of the instance to validate is not within this set, then validation succeeds. Otherwise, the instance MUST be valid against that format attribute.

The list of format attributes defined by the draft can be found <a href="http://tools.ietf.org/html/draft-zyp-json-schema-03#section-5.23">here</tt>.

### Note

Implementations MAY choose to, but are not required to, validate instances against this keyword.

Implementations MAY choose to add additional attributes.

## Valid values

The value for this keyword MUST be a string.

## Example

Given this schema:

```json
{
    "format": "host-name"
}
```

the following instances are valid:

* <tt>foo</tt>;
* <tt>json-schema.org</tt>;
* <tt>my.host</tt>;

the following instances are invalid:

* <tt>mémé</tt>;
* <tt>-x.com</tt>.