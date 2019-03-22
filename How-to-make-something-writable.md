There are two ways to make it possible to write something with a `writer_base`.

The first way is to add an overload to `my_writer::write`.

```C++
struct location
{
   int x, y;
};

struct struct_writer : xlang::text::writer_base<my_writer>
{
    using writer_base::write;

    void write(location const& loc)
    {
        write("{ %, % }", loc.x, loc.y);
    }
};

struct math_writer : xlang::text::writer_base<my_writer>
{
    using writer_base::write;

    void write(location const& loc)
    {
        write("(%, %)", loc.x, loc.y);
    }
};

```

The overloaded `write` technique has the advantage of putting all writable things in one place.

Another way is to give each writable object an `operator()(my_writer& w)` method.

```C++
struct location
{
   int x, y;

   // for struct_writer.write()
   operator()(struct_writer& w) const
   {
       w.write("{ %, % }", x, y);
   }

   // for math_writer.write()
   operator()(math_writer& w) const
   {
       w.write("(%, %)", x, y);
   }

   // for all other writer_base<T>.write()
   template<typename T>
   operator()(xlang::text::writer_base<T>& w) const
   {
       w.write("%, %", x, y);
   }
};
```

The custom `operator()(my_writer&)` technique has the advantage of keeping the formatting with the object. It also permits the formatting to use private methods, and it lets you write a fallback writer that applies to all `writer_base` objects.

