A `xlang::meta::reader::TypeSig` structure represents a type.

# Methods

## Type()

```C++
std::variant<xlang::meta::reader::ElementType, // index 0
             xlang::meta::reader::coded_index<xlang::meta::reader::TypeDefOrRef>,  // index 1
             xlang::meta::reader::GenericTypeIndex, // index 2
             xlang::meta::reader::GenericTypeInstSig> const& // index 3
xlang::meta::reader::ElementType ClassOrValueType() const noexcept;
```
Returns information that identifies the type.

Complexity: O(1)

## Type

```C++
xlang::meta::reader::coded_index<TypeDefOrRef> GenericType() const noexcept;
```

Returns a `coded_index<TypeDefOrRef>` that identifies the parameterized type. For example, this could be ``Windows.Foundation.Collections.IVector`1``. Note that the type name is followed by a backtick and the number of generic arguments (see `GenericArgCount()` below).

Complexity: O(1)

## element_type

```C++
xlang::meta::reader::ElementType element_type() const noexcept;
```

Returns the type category of the type.

Complexity: O(1)

## is_szarray

```C++
bool is_szarray() const noexcept;
```

Indicates whether the type is a single-dimensional zero-based array. If true, then the type reported by the `TypeSig` represents the underlying type of the array (in other words, the type of a single element of the array).

Complexity: O(1).
