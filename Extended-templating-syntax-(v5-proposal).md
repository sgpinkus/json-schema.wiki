## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** Migrated to https://github.com/json-schema-org/json-schema-spec/issues/52

----

### Proposed keywords

Uses existing keyword - proposes extension of [`href`](href) in [LDOs](Link-description-object).

*(Should this syntax also be allowed inside `"$ref"` to allow templating of references?)*

### Purpose

Currently, the only values available for templating in `href` are the object itself, and the immediate children of the object (which must be referred to by their exact name).

This proposed new syntax would allow more powerful templating, specifying values from the data using [Relative JSON Pointer](http://tools.ietf.org/html/draft-luff-relative-json-pointer-00).

It would also allow the re-naming of template variables.  This is useful because in some templates, the variable name is actually included in the results, e.g.

* `/prefix/{?foo,bar,baz}` -> `/prefix/?foo=1&bar=2&baz=3`

### Values

In addition to the existing string values/behaviour for `href`, the following is proposed:

The value of `href` may be an object, containing the following properties:

* `template` - containing a URI template
* `vars` - an object, where all the values are [Relative JSON Pointers](http://tools.ietf.org/html/draft-luff-relative-json-pointer-00)

### Behaviour

To obtain the URI for the link, the URI template in `template` is expanded.  When a variable is referenced by the template, its value is obtained like so:

* if the variable name is a defined property in `vars`, then:
  * the corresponding value in `vars` is interpreted as a Relative JSON Pointer, and resolved relative to the current data instance.
  * the result of resolving the relative pointer is used as the value for the variable in the template
* otherwise, the variable name is percent-decoded and taken as the name of an immediate property.

(Note the complete lack of pre-processing rules - they are not needed here, due to the expressive power of Relative JSON Pointers.)

### Example

Data:
```json
{
    "author": {"id": 241, "name": "Jenny"},
    ...
}
```

Schema:
```json
{
    "links": [
        {
            "rel": "author",
            "href": {
                "template": "/users/{authorId}",
                "vars": {
                    "authorId": "0/author/id"
                }
            }
        }
    ]
}
```

### Concerns

##### Mismatched pre-processing rules

This syntax is in many ways *much simpler* than the existing syntax, because there is no need for escaping rules.  (The current syntax does pre-processing using `(`, `)` and `$`.)

We are faced with a choice, then - to make the new syntax equally complex, or to have complex pre-processing rules for URI Templates in some situations but not others.  (Or, of course, remove the old plain-string syntax, which will impact brevity as well as backwards-compatability.)

##### Usage inside `$ref`

Allowing templating inside `$ref` would force all validators to implement link-parsing - currently, validators can ignore all hyper-schema aspects, which is convenient.

Use inside `$ref` would limit static analysis for schemas.  However, (like `$data`) allowing this keyword in `$ref` would open up quite a lot of expressive power.

Use inside `$ref` would also ruin our ability to describe `$ref` relationships in the meta-schema.  Currently, the `$ref` behaviour is characterised by a `full` link, but allowing templating would undermine that.

##### Current behaviour, and `rel="describedby"`

The behaviour of templating `$ref` can currently be mirrored by adding a `rel="describedby"` link:

```json
{
    "links": [{
        "rel": "describedby",
        "href": "/schemas/{type}"
    }]
}
```

The only difference is that validators are not obliged to take any notice of links.  "Hyper-validators" should, but it is not expected that plain validators would.