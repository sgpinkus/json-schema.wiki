## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Description

A string instance is valid against <tt>pattern</tt> if and only if this keyword's value, which is a regular expression, matches the instance successfully.

**NOTE**: as per the actual definition, regular expression matching succeeds if it matches **anywhere in the input**. Many programming languages (Java, Python, others) have misnamed <tt>.matches</tt> or <tt>.match</tt> functions/methods which anchor regexes (either at the beginning, at the end, or both).

## Valid values

The value of this keyword MUST be a string. The string value MUST be a valid ECMA 262 regular expression.

See <a href="http://www.regular-expressions.info/javascript.html">here</a> for the ECMA 262 regular expression language.

## Examples

_(Note: this example is of course limited; regular expressions are an entire field of study by themselves which has spawned many books. If any, I'd recommend <a href="http://regex.info">this one</a>.)_

Given this schema:

```json
{
    "pattern": "[Ss]mith\\\\b"
}
```

the following values are valid:

* <tt>"My blacksmith produces excellent steel"</tt>;
* <tt>"My name is John Smith, nice to meet you"</tt>;

the following values are not valid:

* <tt>"I am no good at smithing, I'm afraid"</tt>;
* <tt>"We visit the Smithes today"</tt>.