## Offer access over HTTPS
Clients of web services have a high interest in ensuring that they are connected to the service they intend to consume and not to a rogue service masquerading as a trusted entity. To support this, please offer the possibility to **consume your service over HTTPS**.

## Support various formats
Different clients have different needs. By offering them the possibility to **choose between various formats** (XML, JSON, etc.), you improve the usability and accessibility of your service.

## Support data compression
Plain text formats (XML, JSON, CSV, etc.) compress very well. Compressed data are typically several times smaller than uncompressed ones. In our tests, the compressed files were between 3 and ... 47 times smaller than the uncompressed ones, depending on the type of query and the selected formats. So, in order to optimise network transfer times, offer the possibility to **get compressed representations** of the data, using the appropriate HTTP `Accept-Encoding header`.

## Don't forget the web clients
Clients written in Python, Java, .Net, etc. typically won't have any problems getting the data. But what about the HTML5/JavaScript clients running within a browser? Because of the [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy), these won't be able to access your web service without additional work, unless you enable the sharing of resources accross domains. One way of doing that, is to configure your service to **[support CORS headers](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)**. Just make sure the CORS headers are also added in case of errors, else the JavaScript clients will be left clueless about why an error happened.

## Support caching headers
The SDMX RESTful API allows a client to retrieve all data matching a query. In addition, using the `updatedAfter` parameter, it also allows a client to only retrieve what has changed since the last time the query was issued. This is a very powerful feature but it requires smart clients, able to handle partial updates. For the others, there is a 3rd option: retrieve **all data matching the query, but only if some of the matching data have changed**. To do so, simply add support for the caching mechanism offered by HTTP. In that scenario, a client sends an `If-Modified-Since` header, with a timestamp, and the web service returns the data, if something has changed, or an `HTTP 304 Not modified` status code otherwise.