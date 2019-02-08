This module contains functions which are used to compile markdown to HTML. The plugin for the `markdown-it` compiler, which compiles the custom markdown syntax is the default export from `customSyntaxPlugin.ts`.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)

# 1. Tests

The tests use both the `compile` and `getMarkdownFromPage` functions to test that the HTML compiled from the markdown is correct, and that the returned nodes have the correct properties.

All the tests are based on the sample HTML from [parser.ts](tree-parser.ts).
