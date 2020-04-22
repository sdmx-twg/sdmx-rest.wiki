## Offer access over HTTPS
Clients of web services have a high interest in ensuring that they are connected to the service they intend to consume and not to a rogue service masquerading as a trusted entity. To support this, please offer the possibility to **consume your service over HTTPS**, and make sure your **SSL/TLS certificate** is/remains valid (i.e.: the domain/subdomains should match, the certificate should not be expired, etc.).

## Check the mime-type and support various formats
By default, SDMX 2.1 web services are expected to return the most recent version of the SDMX-ML Generic Data format they support. However, clients can use the HTTP Accept header to specify the format they want, so check it and make sure you don't return XML if they asked for JSON ;-). Also, if you don't offer the requested format, simply return an HTTP 406 status code. This being said, if you offer them a **choice between various formats**, you will most likely improve the usability and accessibility of your service, as different clients have different needs. See the section about [HTTP Content Negotiation](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_6_conneg.md) for a list of SDMX formats.

## Support data compression
Plain text formats (XML, JSON, CSV, etc.) compress very well. Compressed data are typically several times smaller than uncompressed ones. In our tests, the compressed files were between 3 and ... 47 times smaller than the uncompressed ones, depending on the type of query and the selected formats. So, in order to optimise network transfer times, offer the possibility to **get compressed representations** of the data, using the appropriate HTTP `Accept-Encoding header`. See the section about [HTTP Content Negotiation](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/4_6_conneg.md) for additional information.

## Support Cross-origin queries
Clients written in Python, Java, .Net, etc. typically won't have any problems getting the data. But what about the HTML5/JavaScript clients running within a browser? Because of the [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy), these won't be able to access your web service without additional work, unless you enable the sharing of resources across domains. One way of doing that, is to configure your service to **[support CORS headers](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)**. Just make sure the CORS headers are also added in case of errors, else the JavaScript clients will be left clueless about why an error happened.

## Support caching headers
The SDMX RESTful API allows a client to retrieve all data matching a query. In addition, using the `updatedAfter` parameter, it also allows a client to only retrieve what has changed since the last time the query was issued. This is a very powerful feature but it requires smart clients, able to handle partial updates. For the others, there is a 3rd option: retrieve **all data matching the query, but only if some of the matching data have changed**. To do so, simply add support for the caching mechanism offered by HTTP. In that scenario, a client sends an `If-Modified-Since` header, with a timestamp, and the web service returns the data, if something has changed, or an `HTTP 304 Not modified` status code otherwise. 

If you add support for caching headers, don't forget to indicate, via the `Vary` header, which HTTP headers should be taken into account by the cache to build the cache key. Typical examples would be the HTTP `Accept` and `Accept-Encoding` header, as you don't want the cache to return SDMX-ML when the client has requested SDMX-JSON...

## Version your API
The SDMX-REST API follows semantic versioning. This means that the type and impact of changes is expressed using an API number made of 3 digits (e.g. v1.2.3).

- The first digit (1 in the above example) indicates that changes (either new features or bug fixes) are not backward compatible.
- The second digit (2 in the above example) indicates that features have been added in a backward compatible manner.
- The third digit (3 in the above example) indicates that bugs have been fixed in a backward compatible manner.

For clients of an SDMX-REST API, this means that only an increment of the first digit might be problematic, while any change to the second or third digit should be transparent to them (i.e. clients might not be able to leverage new features but at least they should not break).

It is considered best practice to version an API, to avoid breaking clients in case of backward incompatible changes. As only changes to the first digit represent changes that are not backward compatible, it is recommended to **version the API based on the value of the first digit only**, e.g. `https://ws-entry-point/v1/`.

## Be liberal in what you accept

It may happen that a client sends a request containing both valid and invalid information. For example, it could be that a data query contains codes that exist in the codelist (which is valid), as well as codes that don't exist in the codelist (which is invalid). In such cases, it is recommended to be lenient and return the data matching the query, instead of throwing an error because of the invalid codes. 

The same applies when all codes supplied are invalid. Instead of throwing an HTTP client error code, it is recommended to return a 204 (No content), to emphasize that an absence of results is an empty but still healthy state.