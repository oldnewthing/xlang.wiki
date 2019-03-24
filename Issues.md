# writer_base

## Open
* `write_printf` should not crash if the result of the `sprintf` exceeds 128 characters.
* `flush_to_file` writes the file in binary format, which does not match the behavior of `flush_to_console`, which is text format.

# row_base

## Open

* `get_list` does not validate that the start and end indice are in range. (Corrupted database.)

# view

## Open

* `as` does not validate alignment, can result in bus errors on alignment-sensitive systems.

# MethodDefSig

## Open

* `Params()` method returns a const vector instead of a pair of iterators like everybody else.

# TypeSig, PropertySig

## Open

* Contains a `m_cmod` which is never used. Are we missing a `CustomMod()` member function?
* PropertSig also has `m_param_count` and `m_params` that are never used.