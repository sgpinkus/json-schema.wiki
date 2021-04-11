## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This information has been migrated to https://github.com/json-schema-org/json-schema-org.github.io/issues/24

----

## Foreword

If you implement JSON Reference support in your JSON Schema implementation, all points below should be considered carefully.

Some of these points are already mentioned by the JSON Reference draft, so if you have read the draft already, this may not be news to you.

## Unable to dereference a URI

This can of course happen. For the most obvious protocol out there, <tt>http</tt>, you may encounter a 404, for instance. Or the URI scheme may not be supported.

It should be noted that the draft _does not_ dictate a specific implementation behavior in this kind of situation. Some implementations may choose to fail, others may not.

## JSON References can be chained

It can happen that you have this reference to resolve:

```json
{
    "$ref": "http://one.site/oneschema.json#"
}
```

and when you resolve that reference, you have _yet another_ JSON reference:

```json
{
    "$ref": "otherschema.json#"
}
```

In this case, you MUST also resolve that reference, and so on, until you fetch content which is not a JSON Reference.

## JSON References can loop
Consider this example:

```json
{
    "a": { "$ref": "#/b" },
    "b": { "$ref": "#/a" }
}
```

Clearly, an infinite loop may arise. Implementations must detect loops in a chain of references being resolved and raise an exception.

## References *through* other references
Consider this example:

```json
{
    "a": { "milk": "cow", "eggs": "bird" },
    "b": { "$ref": "#/a" },
    "c": { "$ref": "#/b/milk" }
}
```
(todo: is this situation resolvable in all cases?? Someone provide an algorithm.)

## A JSON Reference can resolve to anything

A JSON reference is only a URI, and if you happen to be able to dereference that URI, the content type is undefined.

Which means, you may get a valid JSON document which is not a schema. For instance:

```json
3
```

Or you may get something which is not even JSON:

```
Hello!
```
