## The maximum URL length in the RESTful API
Creating RESTful queries with a large number of code selections, revealed the limits of URL length in SDMX RESTful web services. Of course, this is not a matter of the API per se, but a limitation configured in any web service environment, as well as in all known browsers (assuming that browsers are potential clients of a RESTful SDMX web service).

This wiki page explains the standard for the URI length, according to RFC 7230 and RFC 7231, which are part of the Hypertext Transfer Protocol (HTTP/1.1) specifications. These RFCs obsolete the original HTTP/1.1 RFC 2616. According to the former, there is no restriction for the URI lenght; on the contrary there is a recommendation for a minimul length. 

See excerpt from section "3.1.1. Request Line" of [RFC 7230](https://tools.ietf.org/html/rfc7230):

```
   HTTP does not place a predefined limit on the length of a
   request-line, as described in Section 2.5.  A server that receives a
   method longer than any that it implements SHOULD respond with a 501
   (Not Implemented) status code.  A server that receives a
   request-target longer than any URI it wishes to parse MUST respond
   with a 414 (URI Too Long) status code (see Section 6.5.12 of
   [RFC7231]).

   Various ad hoc limitations on request-line length are found in
   practice.  It is RECOMMENDED that all HTTP senders and recipients
   support, at a minimum, request-line lengths of 8000 octets.
   
```

To further explain the 414 error, section "6.5.12. 414 URI Too Long" of [RFC 7231](https://tools.ietf.org/html/rfc7231), states:

```
6.5.12.  414 URI Too Long

   The 414 (URI Too Long) status code indicates that the server is
   refusing to service the request because the request-target (Section
   5.3 of [RFC7230]) is longer than the server is willing to interpret.
   This rare condition is only likely to occur when a client has
   improperly converted a POST request to a GET request with long query
   information, when the client has descended into a "black hole" of
   redirection (e.g., a redirected URI prefix that points to a suffix of
   itself) or when the server is under attack by a client attempting to
   exploit potential security holes.
   
```

Concluding, from the IETF standard's point of view, there is only a recommendation (according to the HTTP/1.1 RFCs) to allow, at least, 8000 bytes for URIs. Hence, there is no provision or specification to be added in the SDMX RESTful API.

Nevertheless, from an SDMX web services point of view, a provision must be taken on the server side, to control the length of the accepted URIs. Any deployed web service depends on the server's configuration for the maximum length of the request URIs, unless there is a restriction within the web service. Popular application servers like Apache Tomcat or MS IIS, have their own configuration for the URI length. For example:

* [LimitRequestLine Directive: for Apache Tomcat](https://httpd.apache.org/docs/current/mod/core.html#limitrequestline)
* [Request Limits <requestLimits> for Microsoft IIS](https://docs.microsoft.com/en-us/iis/configuration/system.webServer/security/requestFiltering/requestLimits/)


Despite the above, all known browsers have their own limits. Altough, strictly speaking, browsers are not the typical RESTful API clients, a significant usage of such web services is performed via the browsers. In that context, the following restrtictions apply to known browsers:

* 2083-byte limit (for most versions of IE) [see also here](https://support.microsoft.com/en-us/help/208427/maximum-url-length-is-2-083-characters-in-internet-explorer)
* Allowed more than 64K in Firefox and Chrome (restricted either by the application memory or input text for URIs)
