The `xlang::text::writer_base<T>` template structure is defined in `text_writer.h` and implements simple buffered text output.

All of the types reside in the `xlang::text` namespace.

# Overview

The `writer_base` buffers text until explicitly flushed, either to the console or to a file. If you fail to flush the `writer_base`, then the output is discarded.

It supports two types of output (which we will call "plain" and "code") and two output buffers.

## Plain vs code output

The `writer_base` does not impose any semantics for "plain" or "code" output, but the intention is that "plain" output is similar to what you get with `printf`, whereas "code" output performs transformations appropriate for emitting code.

To customize plain output, override or overload the `write` method. To customize code output, override or overload the `write_code` method.

The `writer_base` struct provides only one type of `write_code`: It accepts a `std::string_view` and prints it as plain output.

To override `write` or `write_code`, simply implement them in your derived class.

To overload `write`, import the methods from the base class via the `using` declaration, and then add your own overloads.

The `write_code` method cannot be overloaded.

```C++
struct my_writer : xlang::text::writer_base<my_writer>
{
    // Inherit all write() methods from writer_base.
    using writer_base::write;

    // Add one more for our custom type.
    void write(custom_type custom);

    // Override write_code for custom code generation.
    void write_code(std::string_view value);
};
```

# Multiple buffers

The `writer_base` actually consists of two buffers, known as `first` and `second`. Output is appended to the `first` buffer, but you can `swap` the two buffers. When the contents of the writer are flushed, the `first` buffer is written first, followed by the `second` buffer.

The two buffers can be used if you discover information in an order different from the order you need to output it.

Note that output always goes to `first`. If you want to write to `second`, you need to swap, write, and then swap back.

```C++
writer w;

w.write("// Forward declarations\n");

for (auto const item& : items)
{
  // write the forward declaration to the header.
  w.write("struct @;\n", item.name);

  // write the implementation to the footer.
  w.swap();
  generate_definition(w, item);
  w.swap();
}

```

# struct writer_base constructor

    writer_base();

It can throw due to low memory.

# formatted write

    template<typename... Args>
    write(std::string_view const& format_string, Args const&... args);

Produces plain output. The following special character sequences are recognized in the `format_string`:

| Character | Meaning |
|-|-|
| `%` | Take the next variadic argument and `write` it. |
| `@` | Take the next variadic argument and `write_code` it. |
| `^%` | `write` a literal percent sign. |
| `^@` | `write` a literal at-sign. |
| `^^` | `write` a literal hat. |

Any other use of `^` is undefined. (Cannot be last character in the format string, must be followed by `%`, `@`, or `^`.)

Behavior is undefined if the number of insertions does not equal the number of extra arguments.

# Unformatted write

    void write(std::string_view const& value);
    void write(char const value);
    void write(int32_t const value);
    void write(int64_t const value);
    void write(uint64_t const value);
    void write(F const& f); // where F is a functor

Produces plain output.

In the last case, you can pass anything that supports function calls, and it will be called with the derived class as its parameter. For example,

```C++
struct my_writer : xlang::text::writer_base<my_writer>
{
};

my_writer w;
w.write("a%b%c%d", 1, [](my_writer& w) { w.flush_to_console(); }, 2);
```

The above example writes `a1b` to the writer's buffer, and then flushes the writer's buffers to the console, and then writes `c2d` to the writer's buffer.

It is common for the functor to perform additional writing.

# write_printf

    template<typename... Args>
    void write_printf(char const* format, Args const&... args);

Produces plain output by calling `sprintf` with the specified format string and and arguments and writing the result.

If result of the `sprintf` exceeds 128 characters, the behavior is undefined. (Will crash in practice.)

# write_code

    void write_code(std::string_view const& value);

Produces code output. The default implementation treats code output and plain output identically.

# write_temp

    template<typename... Args>
    std::string write_temp(std::string_view const& format_string, Args const&... args);

This produces plain output but captures the result in a `std::string` instead of appending it to the buffer.

*Implementation note*: This method is non-`const` because it is implemented by generating the output to the buffer, then resetting the buffer back to its original contents.

# write_impl

    void write_impl(std::string_view const& value);
    void write_impl(char const value);

Appends the string or character to the output buffer.

You can override these methods to customize output further. For example, the python type writer uses it to apply indentation. Note that if you do override this method, you will probably need to override `write_temp` so its output doesn't get customized.

# Not complete

write_each etc.