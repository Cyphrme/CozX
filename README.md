# Coz x

There are no plans to increase Coz's scope or features in core other than
additional algorithm support.

Coz x (Coz extended) includes additional documentation, extra features,
drafts, proposals, early new algorithms support that's not yet adopted in Coz
core, and extended algorithm support.  

See `CozGoX/normal/normal.go` for an example of a Coz x feature not included in
Coz core.  

Repository structure:
- [Coz][Coz]              Main specification (core) and the Go Coz reference implementation.  
- [CozX][CozX]          Coz extended. Additional documents, discussion, and new algorithms (Not a code repository).
- [CozGoX][CozGoX]    Go implementation of extended features.
- [CozJS][CozJS]        Javascript implementation of Coz core.
- [CozJSX][CozJSX]    Javascript implementation of extended.
- etc...


- Discussion on the main spec or the Go reference implementation should go into
  `Coz`, aka "core".  
- X is also for discussion regarding implementing/supporting new algorithms, as
  implementations of new algorithms will live in x first before being adopted by
  core.  Only established and widely adopted algorithms are eventually included
  into core.  
- Every language that implements Coz should be in it's own respective language
  specific directory (except the Go reference implementation).
- It is suggested that implementation of "x" features should go into the
  appropriate language "x" repository.  



[Coz]:      https://github.com/Cyphrme/Coz
[CozX]:    https://github.com/Cyphrme/CozX
[CozGoX]: https://github.com/Cyphrme/CozGoX
[CozJS]:   https://github.com/Cyphrme/CozeJS
[CozJSX]: https://github.com/Cyphrme/CozeJS

