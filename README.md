# @lezer/cpp

## Exercism's fork

This is Exercism's fork of [@lezer/cpp](https://code.haverbeke.berlin/lezer/cpp).
Exercism uses it, through `@exercism/codemirror-lang-cpp`, to parse the code in the C, C++ and Objective-C editors on [exercism.org](https://exercism.org).
It is published on npm as `@exercism/lezer-cpp`.
Our changes are on the `exercism` branch, and the `main` branch follows upstream.
Below this section, the README is upstream's.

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

The fork also adds an `objc` dialect for Objective-C. To use it, call
`parser.configure({dialect: "objc"})`. The dialect reads `#import`, `@import`,
`@interface`, `@implementation`, `@protocol` and `@end`, methods, `@property`
and `@synthesize`, message sends such as `[list addObject:x]`, `@"strings"`,
`@[...]`, `@{...}`, `@(...)` and `@42` literals, `@selector(...)`, blocks such
as `^(id obj) { ... }` and block types such as `void (^done)(void)`, `for ... in`
loops, `@try`, `@throw`, `@autoreleasepool`, nullability qualifiers and
`NS_ENUM`. Only the dialect produces the tokens that start Objective-C rules, so the parser reads no Objective-C unless the dialect is on.

Each fix has a test in `test/`, and the Objective-C tests are in `test/objc.txt`.

### Install and use

To install it, run:

```
npm install @exercism/lezer-cpp
```

The package exports a Lezer `parser`. To use the parser in CodeMirror, install `@exercism/codemirror-lang-cpp`, which wraps the parser. To parse code directly:

```javascript
import {parser} from "@exercism/lezer-cpp"

const tree = parser.parse("int main() { return 0; }")
```

### Building and testing

To build and test it from a checkout, run `npm install` (which also builds the parser), then `npm test`.

### Contributing

Contributions to this fork follow the Exercism [Code of Conduct](https://exercism.org/docs/using/legal/code-of-conduct).
Please read about how to [contribute to Exercism](https://exercism.org/docs/building).

---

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
