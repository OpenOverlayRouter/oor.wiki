LISPmob supports the following features, as specified by [RFC 6830](http://tools.ietf.org/html/rfc6830):

### Data plane
* `lisptun0` virtual interface
* IPv4-in-IPv4 encapsulation
* IPv6-in-IPv4 encapsulation
* IPv6-in-IPv6 encapsulation
* IPv4-in-IPv6 encapsulation
* Many control plane functions below also need support from the data plane

### Control plane
* Map-Register with a statically configured shared key to a single Map-Server
* Map-Notify messages are verified for validy and the result is logged
* Mapping lookups using a single, statically configured Map-Resolver
* Replying to (Encapsulated) Map-Request messages
* Replying to probe Map-Requests [RLOC probing](https://tools.ietf.org/html/draft-ietf-lisp#section-6.3.2)
* Sending SMR-invoked Map-Requests using a single, statically configured Map-Resolver
