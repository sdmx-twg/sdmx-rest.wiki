Using the HTTP content negotiation mechanism, you can **select the representation** to be returned and you can also instruct the service to **compress the data** to be returned.

For data queries, by default, the web service will return data in SDMX-ML Generic Data format, in the most recent version that the web services support, while for metadata queries, by default, the web service will return data in SDMX-ML Structure format, again in the most recent version that the web services support. 

If you wish to retrieve the data in another format, the appropriate *mime type* should be supplied in the `Accept HTTP header`. The list of supported mime types will vary depending on the web service but SDMX defines the following types:

- `application/vnd.sdmx.genericdata+xml;version=2.1`
- `application/vnd.sdmx.structurespecificdata+xml;version=2.1`
- `application/vnd.sdmx.generictimeseriesdata+xml;version=2.1`
- `application/vnd.sdmx.structurespecifictimeseriesdata+xml;version=2.1`
- `application/vnd.sdmx.data+json;version=1.0.0`
- `application/vnd.sdmx.data+csv;version=1.0.0`
- `application/vnd.sdmx.genericmetadata+xml;version=2.1`
- `application/vnd.sdmx.structurespecificmetadata+xml;version=2.1`
- `application/vnd.sdmx.structure+xml;version=2.1`
- `application/vnd.sdmx.schema+xml;version=2.1`
- `application/vnd.sdmx.structurespecificdata+xml;version=2.1`
- `application/vnd.sdmx.data+json;version=1.0.0-wd`

You can also enable **data compression** using the `Accept-Encoding HTTP header` field. Compressed messages are typically significantly smaller than uncompressed messages, which can lead to some improvements when transferring large amount data over the network.

You can use the `Accept-Language header` to indicate the **language preferences** of the client. Multiple values, along with their respective weights, are possible. For example:

```
Accept-Language: ru, en-gb;q=0.8, en;q=0.7
```

Last but not least, services that support content negotiation should use the `Vary header` to indicate the list of headers that are relevant for that service. This will **help web caches and Content Delivery Networks** to build appropriate cache keys.
