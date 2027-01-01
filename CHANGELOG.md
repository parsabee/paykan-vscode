# Changelog

## [0.0.4] - 2027-01-01

### Added

- The keywords `edit` and `future`, and the built-in trait `Equatable`.
- Arrays in brackets: the `;` before an array's length, in a type (`[int; 3]`, `[T; _]`,
  `Box<[int; 3]>`) or a repeated literal (`[0; 4]`), is scoped
  `punctuation.separator.array-length`, not a statement's end.
- Tests for `weak view`, `shared view`, `atomic fn`, `view` and `edit` match arms, slices
  (`[Str]`) and indexing.

### Changed

- `inout` is now `edit`, following PaykanLang's rename.

### Removed

- `mutable` and `inout` as keywords: they are ordinary names now.
- `errors Name = A | B;` declarations, which the language no longer has.

## [0.0.3] - 2026-12-06

### Added

- The keywords `elif`, `final`, `and`, `or`, `not`, `move`, `async`, `await`, `parallel`,
  `atomic`, `shared`, `mutex`, `mutable`, `lock`, `raise` and `try`.
- Results: `T ! E`, `T ! A | B` and `! E` in types, error arms in `match` (`! e: NotFound`),
  and `errors Name = A | B;` declarations.
- Class headers `extn Base` (the superclass, scoped `entity.other.inherited-class`) and
  `is A & B`, type parameter bounds `<T is A & B>`, `final class`, declarations with `;` for a
  body, `impl !Trait for T;`, and enum variants with fields (`Circle(r: float)`).
- `for x in a..b step s` and `parallel for`, `lock c as v: inout`, `=>` bodies, the range
  operators `..` and `..=`, compound assignments (`+=` … `<<=`, `>>=`), the shifts and the
  bitwise operators (`& | ^ ~`).
- Hexadecimal (`0xFF_00`) and binary (`0b1010`) literals; the forms the compiler rejects
  (`0XFF`, `0o17`, `1_000`, `255u8`) are scoped `invalid.illegal`.
- Type arguments get `punctuation.definition.typeparameters` scopes instead of comparison
  operators: `Box<int>`, `first<Str>(xs)`, `xs.map<float>(f)`, `Box<Box<u8>>`.
- The built-in traits `Copyable`, `Cloneable`, `Sendable`, `Deinitializable` and `Raisable`;
  type names with a privacy prefix (`_Entry`, `__Node`).

### Changed

- `impl`, `extn`, `is`, `errors`, `in` and `step` are keywords only where the language reads
  them as keywords (a declaration's header, a `for` loop's header); elsewhere they are names.
- `Show` is now `Showable`.
- A type before `::` (`Shape::Circle(r)`, `Box::make(1)`) is scoped as a type, not a
  namespace.

### Removed

- `File`, `Error`, `Stdin`, `print`, `println`, `printerr`, `printerrln`, `open` and `len`
  as built-ins: they live in the standard library now (`io::println`, `err::Status`, …),
  or are methods (`xs.len()`).
- The `mov` marker: `mov` is an ordinary name again. `&&`, `||` and `!` as expression
  operators: the language spells them `and`, `or` and `not`.

## [0.0.2] - 2026-10-18

### Added

- `struct`, `trait` and `impl` declarations, with `for` highlighted as a keyword in
  `impl Trait for Type`.
- The keywords `let`, `weak`, `view`, `inout`, `static` and `native`.
- The sized numeric types (`i8` … `i64`, `u8` … `u64`, `unsigned`, `f16`, `f32`, `f64`),
  the builtin traits `Show`, `Hashable` and `ValueType`, `Self`, and the builtin `len`.

### Changed

- `mov` is scoped `invalid.illegal` instead of `invalid.deprecated`, since the language
  now rejects it.

### Removed

- `Int`, `Float`, `Bool`, `Char` and `Tuple` as builtin classes; the language no longer
  has them.

## [0.0.1] - 2026-10-07

### Added

- Syntax highlighting for `.pkn` files: keywords, literals (escapes, floats, tuple
  indices), built-in types and functions, declarations, generics, enum variants,
  module paths and operators. `mov` is marked as invalid, since the language
  removed it.
- Language configuration: `//` comment toggling, bracket matching, auto-closing
  pairs and brace indentation.
