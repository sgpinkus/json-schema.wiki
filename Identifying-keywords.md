## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Note: work in progress

There is a lot to say about <tt>$ref</tt> an <tt>id</tt> in particular, this page tries and extripates useful information for day-to-day use of JSON Schema. If you consider the wording and explanations in this section to be inappropriate, confusing or just plain wrong, please [open an issue](https://github.com/json-schema/json-schema/issues).

## Valid values

All of these three keywords (<tt>$schema</tt>, <tt>$ref</tt> and <tt>id</tt>) MUST be string values. These string values MUST be valid URIs.

## <tt>$schema</tt>

This keyword helps to tell an implementation that the schema is meant to be valid, and validate, according to a current version of the JSON Schema specification. This is a URI. It is recommended at this stage that this URI have this value:

```json
{
    "$schema": "http://json-schema.org/draft-03/schema"
}
```

## <tt>$ref</tt>

<tt>$ref</tt> is a <a href="http://tools.ietf.org/html/draft-pbryan-zyp-json-ref-02">JSON Reference</a>. A JSON Reference is a JSON Object with one member named <tt>$ref</tt>, and as described above, the value for this member MUST be a string and a valid URI.

An important thing to consider is that the JSON Reference draft says the following:

```
Any members other than "$ref" in a JSON Reference object SHALL be ignored.
```

which means, if you see such a schema:

```json
{
    "$ref": "foo://bar/baz",
    "minimum": 3
}
```

then you SHOULD NOT validate the current instance against the <tt>minimum</tt> keyword.

Moreover, <a href="https://github.com/json-schema/json-schema/wiki/$ref-traps">there are traps which you must be aware of</a>.

## <tt>id</tt>

This keyword helps to identify a schema (even an enclosed schema) in a unique way.

Unfortunately, this keyword's description in the current draft is surprisingly vague. Please see <a href="https://github.com/json-schema/json-schema/wiki/The-id-keyword">this page</a> for more information.