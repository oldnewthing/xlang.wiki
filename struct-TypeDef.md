A `xlang::meta::reader::TypeDef` structure represents a type.

**incomplete notes**

# Methods

## TypeName

```C++
std::string_view TypeName() const;
```

Returns the name of the type relative to its namespace.

## TypeNamespace

```C++
std::string_view TypeNamespace() const;
```

Returns the name of the namespace in which the type resides.

## CustomAttribute

```C++
std::pair<xlang::meta::reader::CustomAttribute, xlang::meta::reader::CustomAttribute>
CustomAttribute() const;
```

Returns a range (pair of iterators) that represents the custom attributes associated with this `TypeDef`. If this range is empty, then the `TypeDef` has no attributes.

See also the `get_attribute()` helper function.