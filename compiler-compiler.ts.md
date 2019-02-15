This module contains functions which are used to compile markdown to HTML. The plugin for the `markdown-it` compiler, which compiles the custom markdown syntax is the default export from `customSyntaxPlugin.ts`.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.1 Underlined and crossed out edge cases](#11-underlined-and-crossed-out-edge-cases)
  - [1.2 Autoclosing unterminated tags](#12-autoclosing-unterminated-tags)
  - [1.3 Not autoclosing unterminated tags](#13-not-autoclosing-unterminated-tags)

# 1. Tests

The tests use both the `compile` and `getMarkdownFromPage` functions to test that the HTML compiled from the markdown is correct, and that the returned nodes have the correct properties.

Tests 1.01 to 1.16 are based on the sample HTML from [parser.ts](tree-parser.ts).

## 1.1 Underlined and crossed out edge cases

For text to be both underlined and have a strike-through (line-through in the inline styling), the HTML needs to look like:

``` HTML
<span style="text-decoration:underline line-through">Hello, world!</span>
```

This compiles to:

<span style="text-decoration:underline line-through">Hello, world!</span>

In the custom markdown extension, the syntax used is:

``` text
{text-decoration:underline line-through}Hello, world!{text-decoration:underline line-through}
```

The order of `underline` and `line-through` shouldn't matter, thus the following should be valid:

``` text
{text-decoration:underline line-through}Hello, world!{text-decoration:line-through underline}
```

## 1.2 Autoclosing unterminated tags

This test ensures that the following markdown will have unterminated tags terminated.

i.e. the markdown:

``` text
{color:red}Hello{color:green}Hello
```

will compile to:

``` HTML
<span style="color:red">Hello<span style="color:green">Hello</span></span>
```

## 1.3 Not autoclosing unterminated tags

This test ensures that the following markdown will have unterminated tags converted back to text.

i.e. the markdown:

``` text
{color:red}Hello{color:green}Hello
```

will compile to:

``` HTML
{color:red}Hello{color:green}Hello
```
