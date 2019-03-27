A `xlang::meta::reader::GenericTypeInstSig` structure represents a specialized generic type.

# Methods

## Parent

```C++
xlang::meta::reader::ElementType ClassOrValueType() const noexcept;
```
Returns an `ElementType` that identifies whether the generic type is of class or value type. It will be either `ElementType::ValueType` or `ElementType::Class`.

Complexity: O(1)

## Type

```C++
xlang::meta::reader::coded_index<TypeDefOrRef> GenericType() const noexcept;
```

Returns a `coded_index<TypeDefOrRef>` that identifies the parameterized type. For example, this could be ``Windows.Foundation.Collections.IVector`1``. Note that the type name is followed by a backtick and the number of generic arguments (see `GenericArgCount()` below).

Complexity: O(1)

## Value

```C++
uint32_t GenericArgCount() const noexcept;
```

Returns the number of generic arguments. This is the same number that is suffixed to the `GenericType` name.

Complexity: O(1)

## GenericArgs

```C++
std::pair<std::vector<xlang::meta::reader::TypeSig>::const_iterator,
          std::vector<xlang::meta::reader::TypeSig>::const_iterator>
GenericArgs() const noexcept;
```

Returns a range (pair of iterators) representing the types that form the generic arguments. The size of the range is equal to `GenericArgCount()`.

Complexity: O(1).
