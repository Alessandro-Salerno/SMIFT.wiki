The SMIFT Protocol, or _SMIFTP_ for short, is a set of rules used by clients and servers to communicate on a SMIFT Network. The SMIFT Protocol defines the type and structure of messages, alongside timings, accepted values and other technical details.


## Version 0.1

### History
Development on SMIFTP 0.1 started on May 12th, 2024. This version defines the basic format for SMIFT messages and a few fundamental primitives.

### Technology
Messages in this version of the SMIFT Protocol are sent via TCP through an unsecured channel.

### Encoding
Messages in this version of the SMIFT Protocol use [UTF-8](https://en.wikipedia.org/wiki/UTF-8) encoding and are zero-terminated.