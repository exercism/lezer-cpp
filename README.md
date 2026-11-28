# @exercism/lezer-cpp

This is Exercism's fork of [@lezer/cpp](https://code.haverbeke.berlin/lezer/cpp).
It parses the code in the C and C++ editors on [exercism.org](https://exercism.org),
through `@exercism/codemirror-lang-cpp`. Our changes live on the `exercism`
branch. The `main` branch follows upstream.

The fork parses these, which upstream reports as errors:

- A preprocessor directive on the last line of a file with no newline after it, such as a final `#endif`.
- Empty brace initializers on fields, such as `int x{};` in a class body.
- A trailing comma in a brace initializer after `const`, such as `const int a[2]{1, 2,};`.
- Brace casts on built-in types, such as `size_t{0}` and `char{}`.
- Nested qualified templates closed by `>>>`, such as `std::vector<std::vector<std::vector<int>>>`.
- Template arguments before a brace initializer, such as `constexpr std::array<int, 3> dirs{-1, 0, 1};`.
- Braced default arguments, such as `std::pair<int, int> p = {0, 0}`.
- A stray semicolon after a member function body, such as `Foo() {};`.
- The `not` operator, a comma expression in a `?:` branch, explicit template instantiation (`template struct X<int>;`) and C's `int a[static N]` parameters.

Each fix has a test in `test/`. To build and test it, run `npm install` and then `npm test`.

The upstream README follows.

## @lezer/cpp

This is a C++ grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in a large part on the corresponding
[tree-sitter grammar](https://github.com/tree-sitter/tree-sitter-cpp).

It should be noted that really parsing C++ without a symbol table and
a preprocessor is not really something that is _possible_. The
language is very, very ambiguous when parsed like that. This grammar
tries to pick a likely parse, but is entirely capable of picking the
wrong one.

The code is licensed under an MIT license.
