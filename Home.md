xlang is a header-only library for parsing Windows Runtime metadata files.

Throughout, we write `xmr` as a shorthand for `xlang::meta::reader`.

* [[General usage notes]]
* [[Metadata parser overview|Metadata parser]]
    * [[Metadata cache|cache]]
* Other helpers
    * [[Basic helpers]]
    * [[Command line parser]]
    * [[Text writer]]
    * [[Range helpers]]
    * [[Enum helpers]]
* ...

* [[Issues]]

Left for later:
* byte_view
* file_view

Metadata file format:
* TypedefOrRef, HasConstant, HasCustomAttribute, etc. in enum.h
* Attributes in field.h

