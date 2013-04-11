# Overview
Denominator providers represent backends that are typically, but not necessarily DNS cloud services.  Denominator bundles in a `mock` provider that is in-memory, as well includes providers for `dynect`, `route53`, and `ultradns` cloud services.

# Appendix
## Provider Comparison
The following chart compares known features relevant to Denominator by several cloud providers, not all of which are currently supported.

| Category | AWS Route53 | Neustar UltraDNS | DynECT | EasyDNS | DNSMadeEasy | Rackspace Cloud DNS |
| -------- | ----------- | ---------------- | ------ | ------- | ----------- | ------------------- |
| Api Type | [REST](http://docs.aws.amazon.com/Route53/latest/APIReference/Welcome.html) | [SOAP](https://www.ultradns.net/api/NUS_API_XML_SOAP.pdf) | [REST](https://manage.dynect.net/help/docs/api2/) | [REST](http://docs.sandbox.rest.easydns.net) | [REST](http://www.dnsmadeeasy.com/wp-content/uploads/2012/09/API-Documentationv2.pdf) | [REST](http://docs.rackspace.com/cdns/api/v1.0/cdns-devguide/content/API_Operations-d1e2264.html) |
| Api Endpoints | [global](https://route53.amazonaws.com) | [global](https://ultra-api.ultradns.com) | [global](https://api2.dynect.net) | [global](https://sandbox.rest.easydns.net) | [global](https://api.dnsmadeeasy.com) | [US](https://dns.api.rackspacecloud.com) [UK](https://lon.dns.api.rackspacecloud.com) |
| POPs | [33](http://aws.typepad.com/aws/2012/06/cloudfront-route-53-edge-location-in-sydney-australia.html) | [unpublished](http://www.neustar.biz/enterprise/dns-services/how-external-dns-works) | [17](http://dyn.com/dns/dynect-managed-dns/) | [25](https://web.easydns.com/enterprise_dns/?icode=enterprise) | [20](http://www.dnsmadeeasy.com/technology/network/) | [5](http://www.rackspace.com/knowledge_center/article/rackspace-cloud-dns-faq#whattypeofdnsnetwork) |
| Anycast | [Yes](http://aws.amazon.com/route53/faqs/#Route_53_anycast) | [Yes](http://www.neustar.biz/enterprise/dns-services/how-external-dns-works) | [Yes](http://dyn.com/dns/dynect-managed-dns/) | [Yes](https://web.easydns.com/feature_list.php) | [Yes](http://www.dnsmadeeasy.com/technology/network/) | [Yes](http://www.rackspace.com/cloud/dns/) |
| IPv6 | [AAAA PTR](http://aws.amazon.com/route53/faqs/#Support_for_IPv6) | [AAAA, PTR](https://www.ultradns.net/api/NUS_API_XML.pdf) | [Yes](http://dyn.com/dns/dynect-managed-dns/) | [Yes](https://web.easydns.com/feature_list.php) | [NS Address, AAAA](http://www.dnsmadeeasy.com/support/faqs/#ipv6) | [AAAA PTR](http://docs.rackspace.com/cdns/api/v1.0/cdns-devguide/content/Add_Records-d1e4895.html) |
| Pricing | [Fee](http://aws.amazon.com/route53/pricing/) | [Fee](http://www.dnscomparison.com/ultraprice.html) | [Fee](http://dyn.com/dns/dynect-managed-dns/) | [Fee](https://web.easydns.com/enterprise_dns/?icode=enterprise) | [Fee](http://www.dnsmadeeasy.com/pricing/pricing-page/) | [Free](http://www.rackspace.com/cloud/dns/) |
| Zone scope | account | global | global | | | global

### Route53

The Route 53 api is a REST api, where most variables are encoded as path or query parameters.

#### Authentication

Standard authentication involves a secure hash (signature) of the timestamp of the request (string to sign).  This signature is encoded with the amazon access key in the `X-Amzn-Authorization` header.  As the string to sign includes no unique parameters besides date, any leak of this header can allow arbitrary commands to be executed within the 5-minute skew of the Route53 service.

#### Versioning

Version of Route53 commands are specified via a date, currently `2012-02-29`.  The date of the version is a required parameter in the http request.  Amazon maintains [release notes](http://aws.amazon.com/releasenotes) as well version specific documentation at `http://docs.aws.amazon.com/Route53/VERSION/APIReference` (latest can be substituted `VERSION`).

### DynECT

The DynECT api is an RPC api where kwargs can be represented in XML, json, yaml, and html.

#### Authentication

Authentication of 3-part user credentials results in a session, which must be deleted after use.  These three parts are sent in a POST payload, and include `customer_name`, `user_name`, and `password`. The response includes the `Auth-Token`, which is sent in a header for all future requests. Loss of the `Auth-Token` header will allow arbitrary commands to be executed until the session object is deleted.

#### Versioning

DynECT maintain semantic versions of their API, currently at `3.3.8`. They suggest locking in via the optional `API-Version` header, as otherwise calls default to latest. DynECT does not publish a change log.

### UltraDNS

UltraDNS has a SOAP API defined in documentation and WSDL. Neustar publishes CXF bindings to their SOAP api on [github](https://github.com/ultradns/ultra-java-api).  They are also considering a REST API for launch in Q3 2013.

#### Authentication

UltraDNS authentication is via wsse user/password parameters passed in the SOAP header. Note that accounts that use the api need at least `Technical` permission level in order to use the SOAP api. For example, `Reporting` access is not enough.

#### Versioning

There is only a single [WSDL](http://ultra-api.ultradns.com:8008/UltraDNS_WS/v01?wsdl) file marked as version 1. That said, change log implies API updates occur.