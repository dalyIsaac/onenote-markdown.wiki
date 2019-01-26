This module provides common functions for deleting from a red-black tree.

Deleting nodes from a red-black tree is based on [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer) and [Introduction to Algorithms Third Edition by CLRS](https://labs.xjtudlc.com/labs/wldmt/reading%20list/books/Algorithms%20and%20optimization/Introduction%20to%20Algorithms.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Deletion model](#deletion-model)
  - [1. Deleting nodes](#1-deleting-nodes)
    - [1.1 Scenario 1: simple case](#11-scenario-1-simple-case)
    - [1.2 Sibling `s` is black, and at least one of `s`'s children is red](#12-sibling-s-is-black-and-at-least-one-of-ss-children-is-red)
      - [1.2.1 Scenario 2: right right case](#121-scenario-2-right-right-case)
      - [1.2.2 Scenario 3: right left case](#122-scenario-3-right-left-case)
      - [1.2.3 Scenario 4: left left case](#123-scenario-4-left-left-case)
      - [1.2.4 Scenario 5: left right case](#124-scenario-5-left-right-case)
    - [1.3 Scenario 6: sibling `s` is black, and both its children are black](#13-scenario-6-sibling-s-is-black-and-both-its-children-are-black)
    - [1.4 Sibling `s` is red](#14-sibling-s-is-red)
      - [1.4.1 Scenario 7: sibling `s` is the right child of its parent](#141-scenario-7-sibling-s-is-the-right-child-of-its-parent)
      - [1.4.2 Scenario 8: sibling `s` is the left child of its parent](#142-scenario-8-sibling-s-is-the-left-child-of-its-parent)
    - [1.5 Scenario 9: delete the root](#15-scenario-9-delete-the-root)

# Deletion model

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

## 1. Deleting nodes

Deleting nodes is straightforward, and is an implementation of the red-black `delete` and `delete-fix` functions. These tests ensure that all of the different cases for `fixDelete` are covered. Test cases are based on [Red-Black Tree | Set 3 (Delete)](https://www.geeksforgeeks.org/red-black-tree-set-3-delete-2/).

`fixDelete` (or `delete-fix`) are used to restore the following properties of a red-black tree:

- Property 1: **every node is either red or black**
- Property 2: **the root is black**
- Property 4: **If a node is red, then both its children are black**

The following tests are duplicated for both `ContentNode` and `StructureNode` objects.

### 1.1 Scenario 1: simple case

![Simple delete case](tree/delete.ts/1.1-simple.svg)

### 1.2 Sibling `s` is black, and at least one of `s`'s children is red

#### 1.2.1 Scenario 2: right right case

`s` is the right child of its parent, and `r` is the right child of `s`, or both children of `s` are red.

![Right right case](tree/delete.ts/1.2.1-right-right.svg)

#### 1.2.2 Scenario 3: right left case

`s` is the right child of its parent, and `r` is the left child of `s`.

![Right left case](tree/delete.ts/1.2.2-right-left.svg)

#### 1.2.3 Scenario 4: left left case

`s` is the left child of its parent, and `r` is the left child of `s`, or both children of `s` are red.

![Left left case](tree/delete.ts/1.2.3-left-left.svg)

#### 1.2.4 Scenario 5: left right case

`s` is the left child of its parent, and `r` is the right child.

![Left right case](tree/delete.ts/1.2.4-left-right.svg)

### 1.3 Scenario 6: sibling `s` is black, and both its children are black

1. Perform recoloring.
2. Recur for the parent if the parent is black

![Black sibling with black children case](tree/delete.ts/1.3-black.svg)

### 1.4 Sibling `s` is red

#### 1.4.1 Scenario 7: sibling `s` is the right child of its parent

![Sibling s is the right child of its parent](tree/delete.ts/1.4.1-s-right.svg)

#### 1.4.2 Scenario 8: sibling `s` is the left child of its parent

![Sibling s is the left child of its parent](tree/delete.ts/1.4.2-s-left.svg)

### 1.5 Scenario 9: delete the root

![Deleting the root](tree/delete.ts/1.5-root.svg)
