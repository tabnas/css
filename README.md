# @tabnas/css

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/css-npm.svg)](https://www.npmjs.com/package/@tabnas/css)
[![CI](https://github.com/tabnas/css/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/css/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/css-go.svg)](https://pkg.go.dev/github.com/tabnas/css/go)
[![crates.io](https://tabnas.github.io/status/badges/css-crate.svg)](https://crates.io/crates/tabnas-css)
[![tabnas standard](https://tabnas.github.io/status/badges/css-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

A grammar plugin that teaches the [Tabnas](https://github.com/tabnas/parser)
parser to read [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
(Cascading Style Sheets) and produce a faithful **abstract syntax tree**:
ordered, typed nodes that preserve declaration order, duplicate properties,
rule types, and comments. The AST shape follows the widely used
[`reworkcss/css`](https://github.com/reworkcss/css) model. Available for
TypeScript, Go and Rust, built on the same grammar.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

## Install

```bash
# TypeScript / JavaScript
npm install @tabnas/parser @tabnas/jsonic @tabnas/css

# Go
go get github.com/tabnas/css/go@latest

# Rust
cargo add tabnas-css
```

## One tiny example

**TypeScript.** The plugin layers onto a Tabnas engine:

```js
import { Tabnas } from '@tabnas/parser'
import { jsonic } from '@tabnas/jsonic'
import { Css } from '@tabnas/css'

const c = new Tabnas().use(jsonic).use(Css)

const ast = c.parse('a { color: red; font-size: 12px }')
ast.rules[0].type                  // => 'rule'
ast.rules[0].selectors             // => ['a']
ast.rules[0].declarations[1]       // => { type: 'declaration', property: 'font-size', value: '12px' }
```

The full tree:

```js
c.parse('h1, h2 { margin: 0 }')
// => { type: 'stylesheet', rules: [ { type: 'rule', selectors: ['h1','h2'], declarations: [ { type: 'declaration', property: 'margin', value: '0' } ] } ] }
```

**Go.** `tabnascss.Parse` is the one-call entry point:

```go
import tabnascss "github.com/tabnas/css/go"

ast, _ := tabnascss.Parse(`a { color: red }`)
// ast is map[string]any{"type":"stylesheet","rules":[]any{
//   map[string]any{"type":"rule","selectors":[]any{"a"},"declarations":[]any{
//     map[string]any{"type":"declaration","property":"color","value":"red"}}}}}
```

**Rust.** The crate is a plugin on the Rust build of the engine, as the other
two are on theirs, and `tabnas_css::parse` is the one-call entry point:

```rust
let ast = tabnas_css::parse("a { color: red }").unwrap();
// ast.to_json() is
// {"type":"stylesheet","rules":[{"type":"rule","selectors":["a"],
//   "declarations":[{"type":"declaration","property":"color","value":"red"}]}]}
```

## The AST

A stylesheet is `{ type: 'stylesheet', rules: [ ...nodes ] }`. Each node has a
`type` discriminator:

| `type` | Fields |
|---|---|
| `rule` | `selectors: string[]`, `declarations: Node[]` |
| `declaration` | `property: string`, `value: string` (raw text) |
| `comment` | `comment: string` |
| `media` / `supports` / `document` / `host` | prelude field (for example `media`), `rules: Node[]` (`document` also `vendor`, `''` when unprefixed; `host` has no prelude) |
| `font-face` / `page` | `declarations: Node[]` (`page` also `selectors`, a comma-split group) |
| `keyframes` | `name`, optional `vendor`, `keyframes: Node[]` (each a `keyframe` with `values` + `declarations`) |
| `import` / `charset` / `namespace` | the at-keyword field (for example `import`) |
| `custom-media` | `name`, `media` |

Order and duplicates are preserved (arrays), comments are nodes, and selector
groups become a list:

```js
c.parse('@media screen { a { color: blue } }')
// => { type: 'stylesheet', rules: [ { type: 'media', media: 'screen', rules: [ { type: 'rule', selectors: ['a'], declarations: [ { type: 'declaration', property: 'color', value: 'blue' } ] } ] } ] }
```

### Conformance

The AST is measured against the
[`reworkcss/css`](https://github.com/reworkcss/css) test corpus (pinned at
`ae6a6f9`): **45 of its 46 cases are compared tree-for-tree** against
upstream's own `ast.json`, with and without source positions, in all three
runtimes, and all six of its non-`silent` accept/reject assertions
hold. No case in that corpus is parsed differently by the three runtimes.
Five inputs outside it are: four in the Go port, and 192 nested style rules,
which the Rust engine's own tree form refuses at its depth bound while
`tabnas_css::parse` and the other two runtimes read them. Each is pinned as a
row of [`test/divergent.tsv`](test/divergent.tsv), read by all three suites,
rather than described in prose. The forty-sixth case, a zero-length source, is
asserted explicitly rather than skipped, because it used to be one: `''` now
yields `{ type: 'stylesheet', rules: [] }`, as upstream does, and so does any
non-empty source with no rules.

Deliberately out of scope: CSS Syntax Level 3 *error recovery* (like
reworkcss, this parser rejects an unclosed comment, a missing selector, or an
unclosed block), reworkcss's `{ silent: true }` error-collecting mode, and its
`parent` / `source` back-references.

Fetch the corpus and run the suites with `npm run install-reworkcss-tests`
(from `ts/`) or `scripts/fetch-reworkcss-tests.sh`; it is third-party and is
not committed here.

**CSS Nesting** is supported: a style rule or at-rule nested inside a
declaration block is appended to the parent's `declarations`, in source order:

```js
c.parse('a { color: red; & b { top: 0 } }')
// rule 'a' declarations: [ {declaration color:red}, {rule selectors:['& b'] ...} ]
```

## Options

Pass options as the third `use` argument (TS), to `Parse`/`MakeJsonic` (Go),
or as an `Options` struct (Rust, where the field names are
`lowercase_properties` and `position`):

| Option | Default | Effect |
|---|---|---|
| `lowercaseProperties` | `false` | Lowercase declaration property names (only). |
| `position` | `false` | Attach `position: { start, end }` (1-based `{ line, column }`) to every node. |

```js
new Tabnas().use(jsonic).use(Css, { position: true })
  .parse('a {\n  color: red;\n}')
// every node gains for example position: { start: { line, column }, end: { line, column } }
```

## Reading from a reader

`make` in TypeScript and Rust and `MakeJsonic` in Go build the parser
whole and declare the engine's `lex.window`, so that the engine's reader
entry point, `parseReader`, `ParseReader` or `parse_reader`, reads CSS a
window at a time rather than whole. It gives the tree and the errors that
a parse of the same text gives.

## Documentation

Full documentation follows the [Diátaxis](https://diataxis.fr)
framework: one file per quadrant, per language:

| | TypeScript | Go | Rust |
|---|---|---|---|
| **Tutorial** (learning) | [ts/doc/tutorial.md](ts/doc/tutorial.md) | [go/doc/tutorial.md](go/doc/tutorial.md) | [rs/doc/tutorial.md](rs/doc/tutorial.md) |
| **How-to guide** (tasks) | [ts/doc/guide.md](ts/doc/guide.md) | [go/doc/guide.md](go/doc/guide.md) | [rs/doc/guide.md](rs/doc/guide.md) |
| **Reference** (API + options + AST) | [ts/doc/reference.md](ts/doc/reference.md) | [go/doc/reference.md](go/doc/reference.md) | [rs/doc/reference.md](rs/doc/reference.md) |
| **Concepts** (explanation) | [ts/doc/concepts.md](ts/doc/concepts.md) | [go/doc/concepts.md](go/doc/concepts.md) | [rs/doc/concepts.md](rs/doc/concepts.md) |

Per-language hubs: [`ts/README.md`](ts/README.md),
[`go/README.md`](go/README.md), [`rs/README.md`](rs/README.md).

## Grammar diagram

The grammar is defined once in the top-level
[`css-grammar.jsonic`](css-grammar.jsonic) and embedded into all three
implementations, TypeScript ([`ts/src/css.ts`](ts/src/css.ts)), Go
([`go/css.go`](go/css.go)) and Rust
([`rs/src/grammar.rs`](rs/src/grammar.rs)), by
[`ts/embed-grammar.js`](ts/embed-grammar.js) during the TypeScript build. Edit
the grammar there, not in the generated sources.

As a railroad/syntax diagram, generated from the live grammar with
[`@tabnas/railroad`](https://github.com/tabnas/railroad):

![css grammar railroad diagram](ts/doc/grammar.svg)

ASCII version: [`ts/doc/grammar.txt`](ts/doc/grammar.txt).

## License

MIT. Copyright (c) Richard Rodger.
