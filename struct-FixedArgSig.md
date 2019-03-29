A `xlang::meta::reader::FixedArgSig` structure represents a fixed argument in a custom attribute. See [[struct CustomAttributeSig]] for an example.

# Namespace types

```C++
using value_type = std::variant<
    ElemSig,               // index 0
    std::vector<ElemSig>>; // index 1
```

The value of the `FixedArgSig` can be an `ElemSig` object or a vector or `ElemSig` objects.

# Fields

## value

```C++
value_type value;
```

The value of the fixed argument.
