## THIS WIKI IS OBSOLETE.  PLEASE SEE THE NEW [JSON-SCHEMA-ORG/JSON-SCHEMA-SPEC](http://github.com/json-schema-org/json-schema-spec) REPOSITORY.

----
----

## Assembling data

Say we have a Link Description Object:

    {
        "href": "http://example.com/search",
        "rel": "search",
        "method": "GET",
        "encType": "application/x-www-form-urlencoded",
        "schema": {
            "type": "object",
            "properties": {
                "searchText": {
                    "type": "string",
                    "required": true
                },
                "resultsPerPage": {
                    "enum": [10, 20, 30, 50, 100],
                    "default": 20
                }
            },
            "additionalProperties": false
        }
    }

This link represents a URI for some kind of search service.  However, just making a GET request to <tt>http://example.com/search</tt> will not get us what we want, because the server will not know what we are looking for.

So, to use the link properly, we assemble some data that follows the schema described in the <tt>schema</tt> property: *(note that the <tt>resultsPerPage</tt> property is optional)*

    {
        "searchText": "foo bar",
        "resultsPerPage": 30
    }

Now we are ready to use our link, but how do we communicate this data to the server?  The answer lies in the <tt>encType</tt> property of the link description object.

## Encoding the data

The <tt>encType</tt> property determines the encoding scheme for our data.  In this case, it is <tt>application/x-www-form-urlencoded</tt> - this is the format used in query strings, such as <tt>?foo=bar&baz=qux</tt>.

So the encoding of our submission data using this scheme is <tt>searchText=foo%20bar&resultsPerPage=30</tt>.

## Making the request

Since our <tt>method</tt> is <tt>"GET"</tt>, the appropriate place for us to put this data is in the query string.  So to follow this link, using our custom-made data, we end up making a GET request to the URI: <tt>"http://example.com/search?searchText=foo%20bar&resultsPerPage=30"</tt>.

Making a request to this URI (including the query string) correctly communicates our search requirements to the server, so it can return an appropriate response.