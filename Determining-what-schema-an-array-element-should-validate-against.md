## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----

**NOTE:** This algorithm was included in Draft 04.  Adding the more verbose wording to the web site is tracked at https://github.com/json-schema-org/json-schema-org.github.io/issues/25

----

## Implied keywords

For one array element, the schema which this element must validate against depends on its index in the array and the following keywords:

* <tt>items</tt>,
* <tt>additionalItems</tt>.

**NOTE**: array indices start at 0.

## If <tt>items</tt> is absent

If <tt>items</tt> is absent, its default value is the empty schema. Which means all elements are valid. The end ;)

## If <tt>items</tt> is an object</tt>

In this case, all elements of the array instance MUST be valid against the <tt>items</tt> keyword value, which is a JSON Schema.

## Otherwise: <tt>items</tt> is an array

If this is an array, then the schema is determined by the index of the array element to validate. There are two possibilities:

### The element index is less than, or equal to, the highest index in the <tt>items</tt> array

In this case, the element MUST be valid against the schema found at the given index in the <tt>items</tt> array.

### The element index is greater than the highest index in the <tt>items</tt> array

In this case, it depends on the value of <tt>additionalItems</tt>:

#### If <tt>additionalItems</tt> is boolean <tt>true</tt>, or absent

This is equivalent to <tt>additionalItems</tt> being an empty schema, which means the element always validates successfully.

#### If <tt>additionalItems</tt> is an object

If it is an object, then by the rules, it is a valid JSON Schema. In this case, the element MUST validate successfully against that schema.
