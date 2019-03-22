# writer_base

## Open
* `write_printf` should not crash if the result of the `sprintf` exceeds 128 characters.
* `flush_to_file` should clear the buffers even if the existing file matches the buffers.
* `flush_to_file` writes the file in binary format, which does not match the behavior of `flush_to_console`, which is text format.

## PR submitted

* Formatted `write` should not read past the end of the buffer if `^` is the last character of the format string. [PR 237](https://github.com/Microsoft/xlang/pull/237)
* Formatted `write` should treat `^x` as `x` rather than `^`. [PR 237](https://github.com/Microsoft/xlang/pull/237)

# row_base

## Open

* `get_list` does not validate that the start and end indice are in range. (Corrupted database.)

# cache

## PR submitted

* The `remove_cppwinrt_foundation_types` will create the `Windows.Foundation` and `Windows.Foundation.Numerics` namespaces even if they didn't exist prior to removal. [PR 238](https://github.com/Microsoft/xlang/pull/238)

# view

## Open

* `as` does not validate alignment, can result in bus errors on alignment-sensitive systems.