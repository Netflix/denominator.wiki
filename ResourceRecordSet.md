# Overview
A Zone contains resource records.  Resource records with the same name, class, and type are referred to as Resource Record Sets.  

## Resource Record Sets
A Resource Record Set is what is signed when DNS providers implement DNSSEC.  As DNSSEC is a feature denominator supports, when we list Resource Records, we are actually listing Resource Record Sets.  

For example, the following is a resource record set which contains all ipv4 addresses associated with `www` in the zone `foo.com.` aka `www.foo.com`
```
name          class   type    rdata

www           IN      A       192.168.254.3
www           IN      A       192.168.254.4
www           IN      A       192.168.254.5
```

The denominator `ResourceRecordSet` class implements `Set<T extends RData>` adding fields including `name`, `class`, `type`, and `ttl`. 

## Record Types
### Type Codes are not Enums
Resource records have several commonly used types.  For example, the following record types are familiar and supported across most, if not all DNS servers:
`A, AAAA, CNAME, MX, NS, PTR, SOA, SPF, SRV, TXT`
It is possible to create records that do not have well-known types like `AAAA`. In fact, the spec reserves [many type codes](http://www.iana.org/assignments/dns-parameters/dns-parameters.xml#dns-parameters-3) for your extension pleasure.  Due to this, there are likely conditions where the friendly type is not know.  For example, we know that `AAAA` is type code `28`.  However, we may not know the type corresponding to `32770`.  This means that we cannot use java Enum to represent all types.

## Record Data
In cases where the type of records is not considered when constructing record sets, a simple portable builder is employed, and multiple calls to `add()` add more records.
ex.
```
ResourceRecordSet.builder().type(1).ttl(3600).add("1.2.3.4").add("1.2.3.5").build();
```
This style will be used by conversion functions.

### Type-specific data
While all record data can be represented as an opaque string, well known types have formats specified in an RFC such as [rfc1035](http://tools.ietf.org/html/rfc1035).  For the types that can only have specific formats, we facilitate populating them in a type-safe way.

ex. for `A` records, the data is simple, but is validatable.
```
import static denominator.model.rdata.A.address;
...
ResourceRecordSet.<A>builder().add(address("1.2.3.4"))
                              .add(address("1.2.3.5")).build();
```

ex. for `MX` records, the data has two mandatory parts.
```
import static denominator.model.rdata.MX.preferenceforExchange;
...
ResourceRecordSet.<MX>builder().add(preferenceforExchange(1, "mydomain.com."))
                               .add(preferenceforExchange(2, "server2.mydomain.com.")).build();
```

ex. for `SOA` records, the data is complex.
```
ResourceRecordSet.<SOA>builder().add(SOA.builder()
                                        .ns("ns.mynameserver.com.")
                                        .email("root.ns.mynameserver.com.")
                                        .serial(2004123001)
                                        ....
                                        .build()).build();
```