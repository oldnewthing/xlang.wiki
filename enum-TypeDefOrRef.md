The `xlang::meta::reader::TypeDefOrRef` enum is defined in `meta_reader.h` (via `impl/enum.h`). It describes an entity which could be a `TypeDef` or `TypeDef`.

The `TypeDefOrRef` is often a template parameter to other types.

# coded_index, typed_index

A `typed_index<TypeDefOrRef>` represents a value which could be a reference to a  `TypeDef`, or a reference to a `TypeRef`, or nothing. A `coded_index<TypeDefOrRef>` is  a `typed_index<TypeDefOrRef>` that can tell you what's inside. You will almost always be working with `coded_index`.

## type method

```C++
xlang::meta::reader TypeDefOrRef type() const;
```

The `type` method tells you what is inside the `coded_index`.
