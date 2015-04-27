## Overview

XML schemas can be used to validate SDMX-ML Structure Specific Data messages returned by SDMX web services.

In order to retrieve the schemas, the following syntax can be used:

`protocol://wsEntryPoint/resource/context/agencyID/resourceID/version`

- `protocol`: RESTful web services are typically available over http and https.
- `wsEntryPoint`: The web service entry point indicates the root of the web service.
- `resource`: The resource to be used to retrieve an XML schema is schema.

## Path parameters

### The context path parameter: Defining the constraints that apply to the schema
The `context` determines the constraints that need to be taken into account when generating the schema. If `datastructure` or `metadatastructure` is used, constraints attached to the DSD or MSD must be applied when generating the schema. If `dataflow` or `metadataflow` is used, constraints attached to the dataflow or metadataflow and to the DSD or MSD used in the dataflow or metadataflow must be applied when generating the schema. If `provisionagreement` is used, constraints attached to the provision agreement, as well as to the dataflow or metadatalow used in the agreement and the DSD or MSD used in the dataflow or metadataflow must be applied when generating the schema.

### agencyID, resourceID and version: Identiying the context
The remaining path parameters (`agencyId`, `resourceID` and `version`) are used to identify the desired context. The rules described for metadata queries also apply for identifying the context.

## Example

In order to retrieve the XML schema that defines the validation rules for data structured according to version 1.0 of the ECB_EXR1 DSD maintained by the ECB, the following query should be executed: http://a-sdw-wsrest.ecb.int/service/schema/datastructure/ECB/ECB_EXR1/1.0

Note: The examples on this page use the **test** services provided by the ECB and are therefore not suitable for production use. To retrieve data and metadata from the **production** instance, please use the following [resource](https://sdw-wsrest.ecb.europa.eu) instead.
