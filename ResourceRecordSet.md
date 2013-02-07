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
## Record Types
### Type Codes are not Enums
Resource records have several commonly used types.  For example, the following record types are familiar and supported across most, if not all DNS servers:
`A, AAAA, CNAME, MX, NS, PTR, SOA, SPF, SRV, TXT`
It is possible to create records that do not have well-known types like `AAAA`. In fact, the spec reserves [many type codes](http://www.iana.org/assignments/dns-parameters/dns-parameters.xml#dns-parameters-3) for your extension pleasure.  Due to this, there are likely conditions where the friendly type is not know.  For example, we know that `AAAA` is type code `28`.  However, we may not know the type corresponding to `32770`.  This means that we cannot use java Enum to represent all types.

## Record Data (RData)
While we only support Resource Record Sets, we need to support multiple elements, for example an A record set will have multiple `rdata` elements, each of which contain an IP address.  As the structure of the RData is type-specific, but not all types are known, each element of RData must support exporting itself as a well formatted string.

`AData extends RData` and its toString() emits a simple string:
```
1.2.3.4
```

`SOAData extends RData` and its toString() emits a complex structure:
```
ns.example.com. hostmaster.example.com. (
                              2003080800 ; sn = serial number
                              172800     ; ref = refresh = 2d
                              900        ; ret = update retry = 15m
                              1209600    ; ex = expiry = 2w
                              3600       ; nx = nxdomain ttl = 1h
                              )
```
### Immutability
Denominator employs immutable style.  This implies that all parameters are passed at once to a constructor.  It is widely recognized that factory methods and builders are preferred to constructors since they can hint the names of the parameters.  

#### All RData have a Builder
RData ranges from zero-length to highly structured data.  RData contains an inner static interface Builder with a single build method.  This allows concrete types to define any parameters they need.  
```
RData.Builder<R extends RData> {
   R build();
}
```
The generically parameter on `build()` allows RData-aware collections to add elements and implicitly call `build()` on behalf of the user.

For example, a user can call `rcollection.add(SomeRData.builder().foo("bar"))` as opposed to the more verbose `rcollection.add(SomeRData.builder().foo("bar").build())` when said collection overloads with `add(Builder<R> record)`.

#### Builder shortcuts
We wish to reduce clutter where possible, For example, while technically `A.builder().address("1.2.3.4")` is necessary, a shortcut `a().address("1.2.3.4")` should be exposed to reduce the noise for users. `a()` in this case is a static method.

### Field validation
While all record data can be represented as an opaque string, well known types have formats specified in an RFC such as [rfc1035](http://tools.ietf.org/html/rfc1035).  For the types that can only have specific formats, we facilitate populating them in a type-safe way through builders.  Builders expose parameter names and allow us to validate fields are correct.  Denominator includes a number of common RData types to facilitate easy and safe construction of most records.

ex. `AData` is simple, but is validatable.
```
rData = AData.builder().address("1.2.3.4").build();
```

ex. `MXData` is structured with two mandatory parts.
```
rData = MXData.builder().preference(2).exchange("server2.mydomain.com.").build();
```
ex. `SOAData` is complex.
```
rData = SOAData.builder()
               .ns("ns.mynameserver.com.")
               .email("root.ns.mynameserver.com.")
               .serial(2004123001)
               ....
               .build();
```

### Handling Raw Data (Parsers)
Many users will employ type-safe classes such as `SOAData` to construct record data.  Others, for example those writing parsers, may wish to opt-out of the type safe classes.  For example, it is a common case simply to pass records from one source to another.  Converting to narrowed java types isn't necessary in this case, and attempts to do so would result is a large switch statement or complex factory lookup code.  To facilitate encapsulating raw record data, denominator has a type `RawData`.  `RawData` simply implements RData and forwards all common methods to its string.

Ex. instead of the more verbose and high maintenance approach of type-specific lookups
```
rdata = findParser(row.column(3)).parse(row.column(4));
```
RawData allows a simple pass-through
```
import static denominator.model.rdata.RawData.rawData;
....
rdata = rawData(row.column(4));
```

## ResourceRecordSet

The denominator `ResourceRecordSet` class implements `Set<T extends RData>` adding fields including `name`, `class`, `type`, and `ttl`.   It is an immutable set and contains a convenience builder for adding more `RData` elements.

ex.
```
ResourceRecordSet.<AData> builder()
                 .name("www")
                 .ttl(3600)
                 .add(a().address("192.168.254.3"))
                 .add(a().address("192.168.254.4"))
                 .add(a().address("192.168.254.5")).build();
```

### Parsers
When parsing a sequence of ResourceRecordSets, it is likely generic types are not available and the structure of the rdata is either unknown or not useful.  In this case, `ResourceRecordSet` must be supplied the well-known type or numerical typecode of the records.  Elements are added via usage of `RawData`.
```
import static denominator.model.rdata.RawData.rawData;
....
ResourceRecordSet.<RawData> builder()
                 .name("www")
                 .ttl(3600)
                 .type(1)
                 .add(rawData("192.168.254.3"))
                 .add(rawData("192.168.254.4"))
                 .add(rawData("192.168.254.5")).build();
```