## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This page was written around the time of Draft 03 and is not being updated.

----

## Basic definitions

### JSON Schema

A JSON Schema is a JSON Object, as defined by the [JSON RFC](http://tools.ietf.org/html/rfc4627). The simplest JSON Schema is:

```json
{}
```

also called (quite obviously so) an _empty schema_.

### Parent schema

Schemas _can_ be nested. For instance, this is a legal JSON Schema:

```json
{
    "title": "Parent",
    "properties": {
        "p": { "type": "string" }
    }
}
```

A _parent schema_ is a schema which _enclosing schema_ is itself. In the example above, the schema with name <tt>parent</tt> is a parent schema. <tt>{ "type": "string" }</tt>, however, is not: its enclosing schema is the schema with name <tt>parent</tt>.

### Instance

An _instance_ is any JSON document to be processed by a JSON Schema. And it _does_ mean any: <tt>null</tt> is a valid instance, so is <tt>true</tt>, so is <tt>11.923</tt>, etc.

### Keywords

In the scope of JSON Schema, what is called _members_ (ie, keys of an object) in the JSON RFC will be called **keywords** (or schema keywords).

Schema keywords can be further divided according to their purpose (_OK, I made this up and this is not in the draft yet, but I think it is a decent way of sorting them out_). Each purpose has its own, dedicated wiki page:

* **[identifying keywords](identifying keywords)**: these keywords help identify schemas in a unique way, or find other schemas. There are three such keywords: <tt>$schema</tt>, <tt>$ref</tt> and <tt>id</tt>.
* **[validation keywords](validation keywords)**: these keywords are used to verify the validity of instances against a schema.
* **[documentation keywords](documentation keywords)**: these keywords add documentation to a JSON Schema. This documentation can be displayed to the user interactively (so that she understand the purpose of the data being produced) or used by developers to gain insight into the purpose of data structures.
* **[hyperlink keywords](hyperlink keywords)**: these keywords describe relationships between instances and other resources, including data to submit with the request

### Handling of unknown keywords

Implementations are free to add support for keywords not defined here. However, it can be the case that one implementation "A" give this particular keyword one meaning and implmentation "B" another.

Therefore, it is recommended that unknown keywords be ignored. "Recommended" only because the draft does not actually specify a policy to handle them. In essence, this means that:

```json
{ "foo": "bar" }
```

is equivalent to an empty schema. Ignoring unknown keywords (instead of raising an error, for instance) is also what allows such schemas to be written:

```json
{
    "schema1": { "type": "string" },
    "schema2": { "type": "boolean" }
}
```
