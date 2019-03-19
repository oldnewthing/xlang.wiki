The range helpers are included as part of `meta_reader.h` and they exist in the `xlang::meta::reader` namespace.

These methods operate primarily on ranges that are represented as a pair of iterators: `std::pair<T, T>`.

## begin, end, distance

    template<typename T>
    T const& begin(std::pair<T, T> const& values) noexcept;

    template<typename T>
    T const& end(std::pair<T, T> const& values) noexcept;

    template<typename T>
    difference_type const& distance(std::pair<T, T> const& values) noexcept;

The `xlang::meta::reader::begin` function returns the start of the range.

The `xlang::meta::reader::end` function returns the end of the range.

The `xlang::meta::reader::distance` function returns the number of elements in the range.

## equal_range

    template<typename Container, typename T>
    std::pair<T, T> equal_range(Container const& container, T const& value) noexcept;

    template<typename Container, typename T, typename Compare>
    std::pair<T, T> equal_range(Container const& container, T const& value, Compare compare) noexcept;

The `xlang::meta::reader::equal_range` function extracts the subrange of the provided `container` whose values match the specified `value`. The incoming range must be sorted.

If you pass an optional comparison functor, it is used to determine equality. The provided `container` must be sorted with respect to that comparer.

The `container` is typically a `std::pair<T, T>`, but it can be anything that supports `begin`, `end`, and element comparison with `value`.