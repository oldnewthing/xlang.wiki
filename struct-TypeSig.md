A `xlang::meta::reader::TypeSig` structure represents a type.

# Types

## value\_type

```C++
using value_type =
    std::variant<xlang::meta::reader::ElementType, // index 0
                 xlang::meta::reader::coded_index<xlang::meta::reader::TypeDefOrRef>,  // index 1
                 xlang::meta::reader::GenericTypeIndex, // index 2
                 xlang::meta::reader::GenericTypeInstSig>; // index 3
```

The `TypeSig::value_type` represents the possible values of the `Type()`.

* `ElementType` is used if the type is a predefined type like `System.Int32` or `System.String`.
* `coded_index<TypeDefOrRef>` is used if the type is a user-defined type.
* `GenericTypeIndex` is used to refer to a generic type parameter of the enclosing type. It is not used in metadata. (It would be used in the implementation of a generic method. For example, the `Dictionary<K, V>.Add` method would use `GenericTypeIndex(0)` to refer to `K` and `GenericTypeIndex(1)` to refer to `V`.)
* `GenericTypeInstSig` is used if the type is an instantiation of a generic type.

## Type()

```C++
TypeSig::value_type const& Type() const noexcept;
```
Returns information that identifies the type. See `value_type` above for details.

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
