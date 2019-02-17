This module provides the `splitStructure`, which splits a `StructureNode` into two.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.1 Splitting a populated `StructureNode`](#11-splitting-a-populated-structurenode)
    - [1.1.1 Split the final `StructureNode`](#111-split-the-final-structurenode)
    - [1.1.2 Split the first `StructureNode`](#112-split-the-first-structurenode)
  - [1.2 Splitting the end of a `StructureNode`](#12-splitting-the-end-of-a-structurenode)
    - [1.2.1 Create a new `StructureNode` after the final `StructureNode`](#121-create-a-new-structurenode-after-the-final-structurenode)
    - [1.2.2 Create a new `StructureNode` after the first `StructureNode`](#122-create-a-new-structurenode-after-the-first-structurenode)
  - [1.3 Converts the empty `StructureNode` into a `<br />` tag, and removes the paired end tag](#13-converts-the-empty-structurenode-into-a-br--tag-and-removes-the-paired-end-tag)
    - [1.3.1 Test 1](#131-test-1)
    - [1.3.2 Test 2](#132-test-2)
  - [1.4 Inserts an empty `<br />` tag after the existing `<br />` tag](#14-inserts-an-empty-br--tag-after-the-existing-br--tag)
    - [1.4.1 Test 1](#141-test-1)
    - [1.4.2 Test 2](#142-test-2)
  - [1.5 Reducer test](#15-reducer-test)

# 1. Tests

The following four tests use the OneNote HTML from `parser/parser.test.ts`, from test [1.06 Multiple text tags](parser-parser.ts#106-multiple-text-tags) for the initial `PageContent`.

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{62}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="font-weight:bold">Bold</span> text which has
      <span style="font-style:italic">italics</span> and
      <span style="text-decoration:underline">underlines</span>
    </p>
    <cite
      id="cite:{28216e73-1f0a-05fd-25c5-a04844147e70}{16}"
      style="font-size:9pt;color:#595959;margin-top:0pt;margin-bottom:0pt"
      >Citation</cite
    >
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold">Bold</span> text which has
    <span style="font-style:italic">italics</span> and
    <span style="text-decoration:underline">underlines</span>
</p>
<cite
    style="font-size:9pt;color:#595959;margin-top:0pt;margin-bottom:0pt"
    >Citation
</cite>

![Initial red-black tree](structureTree/split.ts/1.1-initial.svg)

## 1.1 Splitting a populated `StructureNode`

### 1.1.1 Split the final `StructureNode`

This test splits the `StructureNode` which corresponds to the `cite` tag.

The first `StructureNode` will contain: `{!cite} Citat`

The second `StructureNode` will contain: `ion`

![Test 1.1.1 after splitting the `StructureNode`](structureTree/split.ts/1.1.1-final.svg)

### 1.1.2 Split the first `StructureNode`

This test splits the `StructureNode` which corresponds to the `p` tag.

The first `StructureNode` will contain: `**Bold** text which`

The second `StructureNode` will contain: `[ion]( has _italics_ and {text-decoration:underline}underlines{text-decoration:underline})`

![Test 1.1.2 after splitting the `StructureNode`](structureTree/split.ts/1.1.2-final.svg)

## 1.2 Splitting the end of a `StructureNode`

These tests should create new empty `StructureNode`s.

### 1.2.1 Create a new `StructureNode` after the final `StructureNode`

This produces the same red-black tree as [1.1.1 Split the final `StructureNode`](#11-splitting-a-populated-structurenode). However, `node 5` has `length: 0`, and `node 3` has `length: 16`.

![Test 1.2.1 after splitting the `StructureNode`](structureTree/split.ts/1.1.1-final.svg)

### 1.2.2 Create a new `StructureNode` after the first `StructureNode`

This produces the same red-black tree as [1.1.2 Split the first `StructureNode`](#112-split-the-first-structurenode). However, `node 5` has `length: 0`, and `node 1` has `length: 102`.

![Test 1.2.2 after splitting the `StructureNode`](structureTree/split.ts/1.1.2-final.svg)

## 1.3 Converts the empty `StructureNode` into a `<br />` tag, and removes the paired end tag

### 1.3.1 Test 1

The initial page for this test is based on the expected page from [Test 1.2.1](#121-create-a-new-structurenode-after-the-final-structurenode).

### 1.3.2 Test 2

The initial page for this test is based on the expected page from [Test 1.2.2](#122-create-a-new-structurenode-after-the-first-structurenode).

## 1.4 Inserts an empty `<br />` tag after the existing `<br />` tag

### 1.4.1 Test 1

The initial page for this test is based on the expected page from [Test 1.3.1](#131-test-1).

### 1.4.2 Test 2

The initial page for this test is based on the expected page from [Test 1.3.2](#132-test-1).

## 1.5 Reducer test

This test is based on [1.1.2 Split the first `StructureNode`](#112-split-the-first-structurenode) - however it also tests that the reducer works. 
