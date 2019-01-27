This module provides common functions for inserting into a red-black tree.

Inserting nodes into a red-black tree is based on [Introduction to Algorithms Third Edition by CLRS](https://labs.xjtudlc.com/labs/wldmt/reading%20list/books/Algorithms%20and%20optimization/Introduction%20to%20Algorithms.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. `fixInsert`](#1-fixinsert)
  - [1.1 Red uncle cases](#11-red-uncle-cases)
    - [1.1.1 Right red uncle case](#111-right-red-uncle-case)
    - [1.1.2 Left red uncle case](#112-left-red-uncle-case)
  - [1.2 Black uncle cases](#12-black-uncle-cases)
    - [1.2.1 Left left case](#121-left-left-case)
    - [1.2.2 Left right case](#122-left-right-case)
    - [1.2.3 Right right case](#123-right-right-case)
    - [1.2.4 Right left case](#124-right-left-case)
  - [1.3 The inserted node is the root](#13-the-inserted-node-is-the-root)
- [2. `insert`](#2-insert)
  - [2.1 Insert the root of the tree](#21-insert-the-root-of-the-tree)

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

# 1. `fixInsert`

Inserting nodes is straightforward, and is an implementation of the red-black `insert` and `insert-fix` functions. These tests ensure that all of the different cases for `fixInsert` are covered.
Test cases are based on [Red-Black Tree | Set 2 (Insert) by GeeksforGeeks](https://www.geeksforgeeks.org/red-black-tree-set-2-insert/).

`fixInsert` (or `insert-fix`) are used to restore the following properties of a red-black tree:

- Property 2: **the root must be black** (this can occur when the inserted node is the root).
- Property 4: **the inserted node's parent is red**

## 1.1 Red uncle cases

1. Change color of `p` and `u` as `Color.Black`.
2. Change color of `g` as `Color.Red`.
3. Recur for `g`.

The node `4` is the newly inserted node.

### 1.1.1 Right red uncle case

![Right red uncle case](tree/insert.ts/1.1.1-right-red-uncle.svg)

### 1.1.2 Left red uncle case

![Left red uncle case](tree/insert.ts/1.1.2-left-red-uncle.svg)

## 1.2 Black uncle cases

The node `x` is the newly inserted node.

### 1.2.1 Left left case

1. Right rotate `g`
2. Swap colors of `g` and `p`

![Left left black uncle case](tree/insert.ts/1.2.1-left-left.svg)

### 1.2.2 Left right case

1. Left rotate `g`
2. Apply left left case

![Left right black uncle case](tree/insert.ts/1.2.2-left-right.svg)

### 1.2.3 Right right case

1. Left rotate `g`
2. Swap colors of `g` and `p`

![Right right black uncle case](tree/insert.ts/1.2.3-right-right.svg)

### 1.2.4 Right left case

1. Right rotate `p`
2. Apply right right case

![Right left black uncle case](tree/insert.ts/1.2.4-right-left.svg)

## 1.3 The inserted node is the root

![The inserted node is the root](tree/insert.ts/1.3-insert-root.svg)

# 2. `insert`

## 2.1 Insert the root of the tree

This test case ensures that a node can be inserted into an empty tree. Prior to insertion the `root` of the tree is `-1`, or `EMPTY_TREE_ROOT`. After insertion, it becomes `1`.

After insertion, the tree will look like:

![Tree after insertion](tree/insert.ts/1.3-insert-root.svg)
