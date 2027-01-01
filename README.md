# PaykanLang for Visual Studio Code

Syntax highlighting for [PaykanLang](https://github.com/parsabee/PaykanLang) (`.pkn` files).

## Features

- Declarations: `fn` (with `async`, `shared`, `view`, `atomic`, `static` and `native`),
  `class` (`final`, `extn Base`, `is A & B`, or `;` for an empty one), `struct`, `enum`
  (variants with fields), `trait` and `impl … for …` (`impl !Sendable for T;` too).
- Types: built-in types (`int`, `unsigned`, `i8` … `f64`, `Str`, `Obj`), the built-in traits
  (`Showable`, `Equatable`, `Hashable`, `Cloneable`, `Sendable`, `Raisable`, …), `Self`,
  generics and their bounds (`<T is Showable & Eq>`), arrays and slices (`[int; 3]`,
  `[T; _]`, `[Str]`), qualifiers (`shared`, `shared view`, `atomic`, `mutex`, `weak`,
  `weak view`), borrows (`view`, `edit`), futures (`future int`) and results (`T ! E`,
  `T ! A | B`, `! E`).
- Statements and expressions: `if`/`elif`/`else`, `for i in 0..n step 2` (`parallel for` too),
  `match` with error arms (`! e: NotFound`), `lock … as v: edit`, `raise`, `try`, `await`,
  `move`, `and`/`or`/`not`, `=>` bodies and lambdas, ranges, compound and bitwise operators.
- Literals: strings and characters with their escapes, integers (hexadecimal and binary
  too), floats, `True`/`False`, `None`, and tuple indices (`t.0.1`). The number forms the
  compiler rejects (`0XFF`, `0o17`, `1_000`, `255u8`) are marked as invalid.
- Module paths in `import` declarations, `mod::name` qualifiers, and `Enum::Variant`.
- The contextual words `impl`, `extn`, `is`, `in` and `step` are keywords only where the
  language treats them as such; anywhere else they are ordinary names.
- `//` comment toggling, bracket matching, auto-closing pairs and indentation after `{`.

There is no language server yet, so there are no diagnostics, completion or go-to-definition.

## Installing

The extension isn't on the Marketplace yet. Build a `.vsix` and install it:

```sh
npm install
npx vsce package
code --install-extension paykan-0.0.4.vsix
```

Or, in VS Code, run **Extensions: Install from VSIX…** and pick the file.

## Development

The grammar is [`syntaxes/paykan.tmLanguage.json`](syntaxes/paykan.tmLanguage.json). It follows
the lexical rules in PaykanLang's
[`docs/grammar.md`](https://github.com/parsabee/PaykanLang/blob/develop/docs/grammar.md); when the
language gains or loses a keyword, update both.

Tests are [`vscode-tmgrammar-test`](https://github.com/PanAeon/vscode-tmgrammar-test) files in
`tests/`. Each source line is followed by assertion lines that name the scopes a token must have:

```
  x = t.0;
//      ^ constant.numeric.integer.tuple-index.paykan
```

Run them with `npm test`. CI runs the tests and packages the extension on every push and pull
request.

To try a change in VS Code, open this folder and press F5. That starts an Extension Development
Host with the extension loaded; open any `.pkn` file there. **Developer: Inspect Editor Tokens
and Scopes** shows the scopes under the cursor.

## License

MIT
