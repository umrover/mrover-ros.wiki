### C++
- Use clang-format before committing. Read [this for VSCode](https://code.visualstudio.com/docs/cpp/cpp-ide#_code-formatting) and for CLion it should work automatically by detecting the `.clang-format` file.
- *Never use raw pointers*, prefer `std::shared_ptr` etc.
- Check if something exists in the standard library before you reinvent the wheel!
- Prefer `static_cast` etc. instead of C style cast
- Use `auto` on iterator types (ranged for) and *when the type is obvious*, for example casting or `std::make_shared`
- Pass primitives by value (`int`, `float`, etc.) and complex types by reference or `std::shared_ptr`
- Do not use references (&) types for out parameters in functions, prefer returning a struct
- Prefer using an explicit struct instead of `std::pair` or `std::tuple`

### Python
- Currently `pycodestyle`, `flake8`, and `isort` are used as a basic check. Read [this for VSCode](https://code.visualstudio.com/docs/python/linting), ideally you adhere to `pylint` too but it can be very strict so right now it wont be enforced.
- If you are writing a function, *please use [type hinting](https://docs.python.org/3/library/typing.html) for the signature*. For other places, only use if necessary, for example a situation where the types are confusing.