This section describes useful security measures for SDMX web services.

## Authentication

Authentication refers to the process of uniquely identifying an entity. In the context of a web service, service authentication and client authentication are distinct.

Clients of web services have a high interest in ensuring that they are connected to the service they intend to consume and not to a rogue service masquerading as a trusted entity. To support this, use SSL/TLS and offer clients the possibility to consume the web service over HTTPS. This allows the client to validate that the certificate matches the domain name of the service, is issued by a trusted authority, and is not expired.

When restrictions apply to the data and metadata published, it is important for the service provider to be able to uniquely identify the client. To support this requirement, use HTTP basic authentication over SSL/TLS. If stronger authentication is required, use SSL client certificates instead.

## Confidentiality

Confidentiality refers to the process of guaranteeing that resources cannot be accessed by unauthorised users. This requirement is a key requirement for the SDMX web services when restrictions apply to the data and metadata published, as both clients and services have a high interest in ensuring their data is not illegally accessed.

For these web services, use SSL/TLS to support confidentiality during the transfer between the service and
the client. SSL/TLS supports this requirement using a combination of symmetric and asymmetric encryption.

## Integrity

Integrity refers to the process of guaranteeing that resources cannot be accidentally or maliciously modified. Support this requirement using SSL/TLS. SSL/TLS supports this requirement by calcul
ating a message digest.
