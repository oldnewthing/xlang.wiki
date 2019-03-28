A `xlang::meta::reader::CustomAttributeSig` structure represents a custom attribute.

Example:

`[contract(Windows.Foundation.UniversalApiContract, 5)]` is represented as follows:

* `FixedArgs()` is a vector of two `FixedArgSig` elements.
    * Value is an `ElemSig` of type `SystemType` whose name is `Windows.Foundation.UniversalApiContract`.
    * Value is an `ElemSig` of type `uint32_t` whose value is 0x00050000. (Major version in high 16 bits, minor version in low 16 bits.)
* `NamedArgs()` is empty.


# Methods

## FixedArgs()

```C++
std::vector<xlang::meta::reader::FixedArgSig> const& FixedArgs() const noexcept;
```

Returns a vector of `FixedArgSig` objects which represent the fixed arguments to the attribute.

Complexity: O(1)

## NamedArgs

```C++
std::vector<xlang::meta::reader::NamedArgSig> const& NamedArgs() const noexcept;
```

Returns a vector of `NamedArgSig` objects which represent the named arguments to the attribute.

Complexity: O(1)

