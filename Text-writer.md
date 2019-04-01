The `text_writer.h` header file provides basic buffered text output.

All of the types reside in the `xlang::text` namespace.

The basic idea is as follows:

```C++
struct writer : xlang::text::writer_base<writer>
{
   // optional customizations
};

int main(int argc, char** argv)
{
    writer w;

    // Write a formatted message.
    w.write("%, world.\n", "Hello");

    w.flush_to_console();

    return 0;
}
```

* [[writer_base]]
* [[Text writer binding helpers]]
* [[How to make something writable]]
* [[How to derive writers from each other]]
