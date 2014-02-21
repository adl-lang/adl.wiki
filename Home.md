ADL is a framework for building cross language actor systems. It
consists of a domain specific language (DSL) for describing the
systems, code generators for several target languages, and runtimes
for these languages.

The [ADL domain specific language][1] provides a fully typed specification
for the interactions between components and services, independent of
the code implementing these services. 

A variety of [application level communication protocols][4] can be defined
in the ADL language.

The [ADL compiler][2] is used to generate code from ADL source for a
variety of target languages. 

A common problem with systems that rely on code generation is the
"impedance mismatch" between the generated code and the actual
application logic. The ADL compiler addresses this by supporting code
generation in terms of the application logics own types. This feature
is called [custom type mappings][3].

[1]: adl-language
[2]: compiler-usage
[3]: Custom-Type-Mappings
[4]: Application-Communication-Protocols
