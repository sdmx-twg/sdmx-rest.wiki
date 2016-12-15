## Extending the RESTful API
One powerful aspect of RESTful APIs is that they can be easily extended to accommodate more resources or just more parameters. Extending a RESTful API  does not render it incompatible to its predecessor, as long as you respect the existing resources and query parameters and implement them according to the specifications. Following that simple principle, a RESTful API may be extended to fit the requirements of your service.

The purpose of this page is to show how the SDMX RESTful API can be extended by adding the possibility to select the representation using query parameters.

### The Query Parameters
The easiest extension one can perform on a RESTful API is adding custom query parameters. Using path parameters is possible as well but slightly more complex as the order of path parameters is significant. Remember, though, to respect the principle that the parameters do not clash with the query parameters of the original RESTful API specification, e.g. the SDMX RESTful API in our case. Of course, apart from adding new query parameters, the values of the latter may be also extended.

The SDMX RESTful API specifies query parameters for all its resources types, i.e. data, metadata, schemas. Some of the query parameters are common to all those types, e.g. `detail`, while others apply only to some resource types, e.g. the `dimensionAtObservation`. 

Nevertheless, even for the common query parameters, the allowed values may differ according to the resource type. For example, for metadata resources, the `detail` query parameter may take values: `allstubs`, `referencestubs` or `full`, while for data resources, the allowed values are: `full`, `dataonly`, `serieskeysonly` or `nodata`.

#### Order of precedence & default behaviour
As a general rule, any extensions to the SDMX RESTful API have a lower order of precedence compared to the standard functionality. For the specific example of the representation as query parameters, described in this section, the HTTP `Accept` header is higher in the order of precedence. This means that for any vendor specific mime-type in the HTTP `Accept` header the representation query parameters should be ignored.

As a result, SDMX web services implementing the extended query parameters for selecting representation, should consider them only if the HTTP Accept header is none of the mime-types specified by the SDMX standard. For other mime-types specified within the Web Service, it is recommended to follow the same behaviour. Namely, for an SDMX Web Service supporting also the mime-type `application/vnd.sdmx.compactdata+xml` for the SDMX Compact Dataset, the query parameters should be ignored.

Apart from the behaviour and order of precedence in regard to the standard RESTful API specifications, the default behaviour of the extension should be specified, as well.

### The SDMX RESTful API and the browser
The RESTful API has become popular, not only for its simplicity and its power to programmers, but also for being intuitive and easy to use by end users through the browser. Nevertheless, there is one important aspect of the SDMX RESTful API that is not available to end users via browsers, like the format and version of the returned resource.

Currently, the SDMX RESTful API uses the [HTTP content negotiation](https://github.com/sdmx-twg/sdmx-rest/wiki/HTTP-content-negotiation) mechanism to allow clients to select the returned resource representation, e.g. a StructureSpecific dataset, or an SDMX 2.0 Codelist, via the HTTP `Accept` header.

The problem is that end users, on their browser, cannot set the HTTP `Accept` header, unless they use a dedicated extension (aka plugin) such as Postman; hence, they are always presented with the default representation that the specific web service implementation has. For this use case, some providers of SDMX REST web services have extended their API to allow end users to select the required representation.

### Query parameters for representation
As an example of extending the SDMX RESTful API, a proposal for new query parameters is presented here. Since the normative way of the SDMX RESTful specifications for requesting representation is the HTTP content negotiation mechanism and, in principle, the API should not specify the same functionality in alternative ways, this proposal should be treated as a best practice of how to extend the API and not as normative part of the standard.

The *mime types* for the `Accept` header, as specified by the SDMX RESTful API, may be found [here](https://github.com/sdmx-twg/sdmx-rest/wiki/HTTP-content-negotiation) and follow the following pattern:
`application/vnd.sdmx.<representation>+<format>;version=<version>`, where:

* `<representation>` is any of the available SDMX message types, e.g. structurespecific, compact, data, schema, 
*  `<format>` is the technical format, e.g. xml, json, and
*  `<version>` is the version of the representation.

In the example presented here, the `<format>` will be omitted, since two parameters can sufficiently describe the required representation. Hence, two new query parameters may be specified to allow for a similar functionality, i.e. `formatVersion` and `format`. The latter is proposed as a more generic term compared to representation, in order to include the mime-type `<format>` part.

#### The `format` query parameter
The `format`, as explained above, represents a combination of the representation and technical format of the messages. Hence, it includes the following possible values:

* `genericdata` for the SDMX-ML Generic Dataset
* `structurespecificdata` for the SDMX-ML Structure Specific Dataset
* `generictimeseriesdata` for the SDMX-ML Generic Time Series Dataset
* `structurespecifictimeseriesdata` for the SDMX-ML Structure Specific Time Series Dataset
* `genericmetadata` for the SDMX-ML Generic Reference Metadataset
* `structurespecificmetadata` for the SDMX-ML Structure Specific Reference Metadataset
* `structure` for all SDMX-ML Structural Metadata
* `schema` for all SDMX XML Generated Schema 
* `jsondata` for the SDMX-JSON Dataset

#### The `formatVersion` query parameter
The `formatVersion` represents the version of the message format, for any format specified by the `format` query parameter.

The versions per the available formats, may be found in the section [HTTP content negotiation](https://github.com/sdmx-twg/sdmx-rest/wiki/HTTP-content-negotiation)

#### Default behaviour
The default behaviour of this extension is as follows:

* Omitting both attributes: falls back to the standard's default behaviour.
* Omitting `formatVersion`: the Web Service may define the default version; following the  SDMX general behaviour against versions, the latest available should be used.
* Omitting `format`: the attribute `formatVersion` should be also ignored, if specified.

#### Examples
To retrieve an SDMX-ML 2.1 Structure Specific dataset, using the representation query parameters:
```
http://ws-entry-point/data/EXR/M.USD.EUR.SP00.A?format=structurespecificdata&formatVersion=2.1
```

To retrieve an SDMX-ML 2.1 Codelist, using the representation query parameters:
```
http://ws-entry-point/codelist/ECB/CL_FREQ?format=structure&formatVersion=2.1
```

To retrieve a json dataset, using the representation query parameters:
```
http://ws-entry-point/data/EXR/M.USD.EUR.SP00.A?format=jsondata&formatVersion=1.0.0-wd
```