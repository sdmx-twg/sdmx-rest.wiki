## Types of metadata

Various metadata resources can be retrieved from an SDMX web service. Below is a list of popular types of metadata, that you will typically find in SDMX web services.

- `Concept schemes`: In order to make sense of some statistical data, we need to know the *concepts* associated with them. For example, on its own, the figure 1.2953 is pretty meaningless, but if we know that this is an exchange rate for the US dollar against the euro on 23 November 2006, it starts making more sense. The various concepts used in the SDW are grouped into collections known as *concept schemes*.
- `Codelists`: Some of the concepts can be *free text* (such as a comment about a particular observation value) but others take their values from a *controlled vocabulary list* (such as, for example, a list of countries). These are known as *codelists* in SDMX.
- `Data structure definitions`: All the concepts that describe a particular domain (such as exchange rates or inflation) are grouped into a *data structure definition (DSD)*. In a DSD, concepts are divided into *dimensions* and *attributes*. Dimensions, when combined, allow to uniquely *identify* statistical data. Attributes on the other hand do not help identifying statistical data, but add useful information (like the unit of measure or the number of decimals). In order to perform granular data queries, one must know the concepts that are used as dimensions, as well as their allowed values (as defined in the code lists).
- `Dataflows`: Dataflows represent the data that cover a particular domain (such as, for example, balance of payments). A *dataflow* provides a reference to the data structure definition that applies for a particular domain, thereby indicating how the data for that domain will look like.
- `Organisation schemes`: Organisations that play a role in a particular statistical context are defined in *organisation schemes*. The type of organisation scheme will depend on the role played by a particular organisation (*data consumer*, *data provider*, *maintenance agency*). Organisations that define the metadata used in a particular context are known as maintenance agencies and are grouped together in an agency scheme.

## Query syntax

The following syntax is used for metadata queries:
protocol://wsEntryPoint/resource/agencyID/resourceID/version?detail=value&references=value.

- `protocol`: Web services are typically available over http and https.
- `wsEntryPoint`:  The web service entry point indicates the root of the web service.
- `resource`: The following resources are typically made available by SDMX web services: datastructure, metadatastructure, categoryscheme, conceptscheme, codelist, hierarchicalcodelist, organisationscheme, agencyscheme, dataproviderscheme, dataconsumerscheme, organisationunitscheme, dataflow, metadataflow, reportingtaxonomy, provisionagreement, structureset, process, categorisation, contentconstraint, actualconstraint, allowedconstraint, attachmentconstraint, structure

## Path parameters

The path parameters are used to identify a particular metadata resource. In SDMX, a resource of a particular type (such as a code list) can be uniquely identified by combining the *identifier of the agency* maintaining the resource, the *identifier of the resource* and the *version* number. When the version number is not supplied, the `latest` version of the resource is returned.

Let's take the example of the first version (1.0) of the frequency code list (with id CL_FREQ), maintained by the European Central Bank (id is ECB). In order to retrieve this, the following should be used: 
http://a-sdw-wsrest.ecb.int/service/codelist/ECB/CL_FREQ/1.0.

## Query parameters

The query parameters are used to further describe the desired results. There are two allowed parameters: `references` and `detail`.

### The references query parameter: Resolving dependencies

Using the `references` parameter, you can for example instruct the web service to return (or not) the **artefacts referenced by the artefact to be returned** (for example, the code lists and concepts used by the data structure definition matching the query). You can also retrieve the **artefacts that use the matching artefact** (for example, the dataflows that use the data structure definition matching the query). Possible values are:

- `none`: No references will be returned. This is the default.
- `parents`: The artefacts that use the artefact matching the query (for example, the dataflows that use the data structure definition matching the query) will be returned.
- `parentsandsiblings`: The artefacts that use the artefact matching the query, as well as the artefacts referenced by these artefacts will be returned.
- `children`: The artefacts referenced by the matching artefact will be returned (for example, the concept schemes and code lists used in a DSD).
- `descendants`: References of references, up to any level, will also be returned.
- `all`: The combination of parentsandsiblings and descendants.
- In addition, a `concrete type` of resource, may also be used (for example, references=codelist).

### The detail query parameter: Defining the amount of details

Using the detail parameter, you can specify the **desired amount of information to be returned**. For example, it is possible to instruct the web service to return only basic information about the resource (i.e.: its id, agency id, version and name. This is also known in SDMX as a stub). The allowed values are:

- `allstubs`: All artefacts will be returned as stubs.
- `referencestubs`: The referenced artefacts will be returned as stubs.
- `referencepartial`: The referenced item schemes should only include items used by the artefact to be returned. For example, a concept scheme would only contain the concepts used in a DSD, and its `isPartial` flag would be set to `true`. As another example, if a dataflow is constrained, then the codelists returned should only contain the subset of codes allowed by that constraint.
- `allcompletestubs`: All artefacts should be returned as complete stubs, containing identification information, the artefacts' name, description, annotations and isFinal information.
- `referencecompletestubs`: The referenced artefacts should be returned as complete stubs, containing identification information, the artefacts' name, description, annotations and isFinal information.
- `full`: All available information for all artefacts will be returned. This is the default.

Especially for the Item Query (i.e., the ability to request one or more Items of an Item Scheme), the full details of the Items requested are the following:
* Identification
* Names
* Descriptions
* Annotations
* Other details except Items

Since details are not exactly the same for all Item Schemes, the following table provides these details per Artefact type (`@` is used for XML attributes and `/` for XML elements).

| Item | flat/nested | Details in Item Query |
| ---- | ----------- | --------------------- |
| Code | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent |
| Concept | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent, /CoreRepresentation, /ISOConceptReference |
| Agency | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| DataProvider | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| DataConsumer | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Contact |
| OrganisationUnit | flat | @id, @urn, @uri, /Annotations, /Name, /Description, /Parent, /Contact |
| Category | nested | @id, @urn, @uri, /Annotations, /Name, /Description |
| ReportingCategory | nested | @id, @urn, @uri, /Annotations, /Name, /Description, /StructuralMetadata, /ProvisioningMetadata |

While most Item Schemes are flat, hence the above table is easy to interprete, for Category Schemes and Reporting Taxonomies (which have a nested structure) the above table indicates that any child Item(s) of the Item(s) requested must not be included in an Item Query request.

Further to the above, the reference resolution mechanism will be applied to all Items returned. For example, querying for a Category which has two ancestors in the hierarchy of the Category Scheme, will result into returning three Categories (the requested one and its ancestors), as well as all references of those three Categories.

### Applicability of detail=referencepartial on the returned item schemes

`referencepartial` applies to any dependency, regardless of its level. The table below describes the impact of using `referencepartial` on the referenced item schemes.

| Maintainable artefact	| Meaning of detail=referencepartial |
| --------------------- | ---------------------------------- |
| AgencyScheme | Only the agencies maintaining the returned structures should be included in the returned agency scheme(s) |
| CategoryScheme | Only the categories referenced by the returned categorisations or structure sets should be included in the returned category scheme(s) |
| Codelist | Only the codes referenced by the returned categorisations, constraints, hierarchies or structure sets should be included in the returned codelist(s) |
| ConceptScheme | Only the concepts referenced by the returned categorisations, data structure definitions, metadata structure definitions or structure sets should be included in the returned concept scheme(s) |
| DataConsumerScheme | Only the data consumers referenced by the returned categorisations, metadata structure definitions or structure sets should be included in the returned data consumer scheme(s) |
| DataProviderScheme | Only the data providers referenced by the returned categorisations, constraints, provision agreements, metadata structure definitions or structure sets should be included in the returned data provider scheme(s) |
| HierarchicalCodelist | Only the hierarchies referenced by the returned categorisations or structure sets should be included in the returned hierarchical codelist(s) |
| OrganisationUnitScheme | Only the organisation units referenced by the returned categorisations, constraints, metadata structure definitions or structure sets in the returned organisation unit scheme(s) |
| ReportingTaxonomy | Only the reporting categories referenced by the returned categorisations or structure sets should be included in the reporting taxonomy |
 
For example, a dataflow only references a data structure definition and, in addition, it may be referenced by one or more constraints. In case `references` is set to `all` and `detail` is set to `referencepartial`, the following should apply to the returned item schemes:

- The concept scheme(s) should only include the concepts referenced by the data structure referenced by target dataflow;
- The codelist(s) should only include the codes referenced by the constraint(s) referencing the target dataflow;
- The data provider schemes(s) should only include the data provider(s) that are linked to the target dataflow via a provision agreement
- The agency scheme(s) should only include the agencies maintaining the structural metadata to be returned (dataflow, constraints, data structures, etc.)

## Examples

- To retrieve version 1.0 of the DSD with id ECB_EXR1 maintained by the ECB, as well as the code lists and the concepts used in the DSD: http://a-sdw-wsrest.ecb.int/service/datastructure/ECB/ECB_EXR1/1.0?references=children.

- To retrieve the latest version in production of the DSD with id ECB_EXR1 maintained by the ECB, without the code lists and concepts of the DSD: http://a-sdw-wsrest.ecb.int/service/datastructure/ECB/ECB_EXR1.

- To retrieve all DSDs maintained by the ECB, as well as the dataflows using these DSDs: http://a-sdw-wsrest.ecb.int/service/datastructure/ECB?references=dataflow.

- To retrieve the latest version in production of all code lists maintained by all maintenance agencies, but without the codes: http://a-sdw-wsrest.ecb.int/service/codelist?detail=allstubs.

- The structure keyword can be used to retrieve metadata regardless of their type (code list, concept scheme, etc.). For example, to retrieve, as stubs, the latest version in production of all maintainable artefacts maintained by the ECB: http://a-sdw-wsrest.ecb.int/service/structure/ECB?detail=allstubs.

Note: The examples on this page use the **test** services provided by the ECB and are therefore not suitable for production use. To retrieve data and metadata from the **production** instance, please use the following [resource](https://sdw-wsrest.ecb.europa.eu) instead.