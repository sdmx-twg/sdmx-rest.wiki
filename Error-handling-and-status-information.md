SDMX RESTful web services return errors using an HTTP status code and you might encounter the following ones:
- `Syntax error (400)`: If there is a syntactic issue with the parameters you supplied, a 400 HTTP status code will be returned.
- `Semantic error (403)`: If your request is syntactically correct but fails a semantic validation, a 403 code will be returned. For example, a registry client could send a request to update a artefact marked as `final`, which is an operation that is not allowed in SDMX.
- `No results found (404)`: A 404 HTTP status code will be returned if there are no results matching the query.
- `Not Acceptable (406)`: If you ask for a resource representation that the web service does not offer, a 406 HTTP status code will be returned.
- `Response size exceeds limit (413)`: If the web service considers you too greedy, you will get a 413 HTTP status code.
- `Internal Server Error (500)`: When there is an issue with the web service, a 500 HTTP status code will be returned. Someone, somewhere, is having a bad day...
- `Not implemented (501)`: Web services may offer only a subset of the functionality offered by the SDMX RESTful web service specification. When you use a feature that is not (yet) implemented, a 501 HTTP status code will be returned.
- `Service unavailable (503)`: If the web service is temporarily unavailable, a 503 HTTP status code will be returned.

Apart from the error codes mentioned above, there are a few additional [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) that are typically encountered when consuming a SDMX RESTful web service. These are:

- `Success (200)`: This is the standard response for successful HTTP requests. With `GET` requests, it is used to indicate that the request was successfully processed and that the data are available in the body of the response.
- `No changes (304)`: This is used to indicate that there are no changes since the version specified by the request headers `If-Modified-Since` or `If-None-Match`. The response does not include matching data, as the client can still use the previously-downloaded copy.
