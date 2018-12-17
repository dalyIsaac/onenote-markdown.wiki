This module provides functions and an interface definition for deleting string content from a page.

Deleting content from a page entails creating and modifying nodes inside a page's piece table. The souce code for deleting nodes is based on both the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer) and [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/2017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Deletion model](#deletion-model)
  - [1 Deleting nodes](#1-deleting-nodes)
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
  - [2 Deleting content](#2-deleting-content)
    - [2.1 Scenario 1: delete inside a single node](#21-scenario-1-delete-inside-a-single-node)
      - [2.1.1 Scenario 1a: delete from the start to the end of a node](#211-scenario-1a-delete-from-the-start-to-the-end-of-a-node)
        - [2.1.1.1 Test 1](#2111-test-1)
        - [2.1.1.2 Test 2](#2112-test-2)
        - [2.1.1.3 Test 3](#2113-test-3)
        - [2.1.1.3 Test 4](#2113-test-4)
      - [2.1.2 Scenario 1b: delete from the start of a node to a point in the node](#212-scenario-1b-delete-from-the-start-of-a-node-to-a-point-in-the-node)
        - [2.1.2.1 Test 1](#2121-test-1)
        - [2.1.2.2 Test 2](#2122-test-2)
        - [2.1.2.2 Test 3](#2122-test-3)
        - [2.1.2.2 Test 4](#2122-test-4)
        - [2.1.2.2 Test 5](#2122-test-5)
        - [2.1.2.2 Test 6](#2122-test-6)
      - [2.1.3 Scenario 1c: delete from a point in a node to the end of the node](#213-scenario-1c-delete-from-a-point-in-a-node-to-the-end-of-the-node)
        - [2.1.3.1 Test 1](#2131-test-1)
        - [2.1.3.2 Test 2](#2132-test-2)
        - [2.1.3.3 Test 3](#2133-test-3)
        - [2.1.3.4 Test 4](#2134-test-4)
        - [2.1.3.5 Test 5](#2135-test-5)
        - [2.1.3.6 Test 6](#2136-test-6)
        - [2.1.3.7 Test 7](#2137-test-7)
      - [2.1.4 Scenario 1d: delete from a point in a node to another point in the node](#214-scenario-1d-delete-from-a-point-in-a-node-to-another-point-in-the-node)
        - [2.1.4.1 Test 1](#2141-test-1)
        - [2.1.4.2 Test 2](#2142-test-2)
        - [2.1.4.3 Test 3](#2143-test-3)
        - [2.1.4.4 Test 4](#2144-test-4)
        - [2.1.4.5 Test 5](#2145-test-5)
        - [2.1.4.6 Test 6](#2146-test-6)
        - [2.1.4.7 Test 7](#2147-test-7)
    - [2.2 Scenario 2: delete across multiple nodes](#22-scenario-2-delete-across-multiple-nodes)
      - [2.2.1 Scenario 2a: delete from the start of a node to the end of another node](#221-scenario-2a-delete-from-the-start-of-a-node-to-the-end-of-another-node)
        - [2.2.1.1 Test 1](#2211-test-1)
        - [2.2.1.2 Test 2](#2212-test-2)
        - [2.2.1.3 Test 3](#2213-test-3)
        - [2.2.1.4 Test 4](#2214-test-4)
        - [2.2.1.5 Test 5](#2215-test-5)
        - [2.2.1.6 Test 6](#2216-test-6)
        - [2.2.1.7 Test 7](#2217-test-7)
        - [2.2.1.8 Test 8](#2218-test-8)
      - [2.2.2 Scenario 2b: delete from the start of a node to a point in a node](#222-scenario-2b-delete-from-the-start-of-a-node-to-a-point-in-a-node)
        - [2.2.2.1 Test 1](#2221-test-1)
        - [2.2.2.2 Test 2](#2222-test-2)
        - [2.2.2.3 Test 3](#2223-test-3)
        - [2.2.2.4 Test 4](#2224-test-4)
      - [2.2.3 Scenario 2c: delete from a point in a node to the end of another node](#223-scenario-2c-delete-from-a-point-in-a-node-to-the-end-of-another-node)
        - [2.2.3.1 Test 1](#2231-test-1)
        - [2.2.3.2 Test 2](#2232-test-2)
        - [2.2.3.3 Test 3](#2233-test-3)
        - [2.2.3.4 Test 4](#2234-test-4)
        - [2.2.3.5 Test 5](#2235-test-5)
        - [2.2.3.6 Test 6](#2236-test-6)
      - [2.2.4 Scenario 2d: delete from a point in a node to a point in another node](#224-scenario-2d-delete-from-a-point-in-a-node-to-a-point-in-another-node)
        - [2.2.4.1 Test 1](#2241-test-1)
        - [2.2.4.2 Test 2](#2242-test-2)
        - [2.2.4.3 Test 3](#2243-test-3)
        - [2.2.4.4 Test 4](#2244-test-4)
        - [2.2.4.5 Test 5](#2245-test-5)

# Deletion model

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

## 1. Deleting nodes

Deleting nodes is straightforward, and is an implementation of the red-black `delete` and `delete-fix` functions. These tests ensure that all of the different cases for `fixDelete` are covered. Test cases are based on [Red-Black Tree | Set 3 (Delete)](https://www.geeksforgeeks.org/red-black-tree-set-3-delete-2/).

`fixDelete` (or `delete-fix`) are used to restore the following properties of a red-black tree:

- Property 1: **every node is either red or black**
- Property 2: **the root is black**
- Property 4: **If a node is red, then both its children are black**

### 1.1 Scenario 1: simple case

![Simple delete case](delete.ts-images/1.1-simple.svg)

### 1.2 Sibling `s` is black, and at least one of `s`'s children is red

#### 1.2.1 Scenario 2: right right case

`s` is the right child of its parent, and `r` is the right child of `s`, or both children of `s` are red.

![Right right case](delete.ts-images/1.2.1-right-right.svg)

#### 1.2.2 Scenario 3: right left case

`s` is the right child of its parent, and `r` is the left child of `s`.

![Right left case](delete.ts-images/1.2.2-right-left.svg)

#### 1.2.3 Scenario 4: left left case

`s` is the left child of its parent, and `r` is the left child of `s`, or both children of `s` are red.

![Left left case](delete.ts-images/1.2.3-left-left.svg)

#### 1.2.4 Scenario 5: left right case

`s` is the left child of its parent, and `r` is the right child.

![Left right case](delete.ts-images/1.2.4-left-right.svg)

### 1.3 Scenario 6: sibling `s` is black, and both its children are black

1. Perform recoloring.
2. Recur for the parent if the parent is black

![Black sibling with black children case](delete.ts-images/1.3-black.svg)

### 1.4 Sibling `s` is red

#### 1.4.1 Scenario 7: sibling `s` is the right child of its parent

![Sibling s is the right child of its parent](delete.ts-images/1.4.1-s-right.svg)

#### 1.4.2 Scenario 8: sibling `s` is the left child of its parent

![Sibling s is the left child of its parent](delete.ts-images/1.4.2-s-left.svg)

### 1.5 Scenario 9: delete the root

![Deleting the root](delete.ts-images/1.5-root.svg)

## 2. Deleting content

The implementation for inserting content relies on a custom model. There are eight scenarios for deletion.

### 2.1 Scenario 1: delete inside a single node

#### 2.1.1 Scenario 1a: delete from the start to the end of a node

##### 2.1.1.1 Test 1

![Scenario 1a tree test 1](delete.ts-images/2-1-1-1.svg)

##### 2.1.1.2 Test 2

![Scenario 1a tree test 2](delete.ts-images/2-1-1-2.svg)

##### 2.1.1.3 Test 3

![Scenario 1a tree test 3](delete.ts-images/2-1-1-3.svg)

##### 2.1.1.3 Test 4

![Scenario 1a tree test 4](delete.ts-images/2-1-1-4.svg)

#### 2.1.2 Scenario 1b: delete from the start of a node to a point in the node

##### 2.1.2.1 Test 1

![Scenario 1b tree test 1](delete.ts-images/2-1-2-1.svg)

##### 2.1.2.2 Test 2

![Scenario 1b tree test 2](delete.ts-images/2-1-2-2.svg)

##### 2.1.2.2 Test 3

![Scenario 1b tree test 3](delete.ts-images/2-1-2-3.svg)

##### 2.1.2.2 Test 4

![Scenario 1b tree test 4](delete.ts-images/2-1-2-4.svg)

##### 2.1.2.2 Test 5

![Scenario 1b tree test 5](delete.ts-images/2-1-2-5.svg)

##### 2.1.2.2 Test 6

![Scenario 1b tree test 6](delete.ts-images/2-1-2-6.svg)

#### 2.1.3 Scenario 1c: delete from a point in a node to the end of the node

##### 2.1.3.1 Test 1

![Scenario 1c tree test 1](delete.ts-images/2-1-3-1.svg)

##### 2.1.3.2 Test 2

![Scenario 1c tree test 2](delete.ts-images/2-1-3-2.svg)

##### 2.1.3.3 Test 3

![Scenario 1c tree test 3](delete.ts-images/2-1-3-3.svg)

##### 2.1.3.4 Test 4

![Scenario 1c tree test 4](delete.ts-images/2-1-3-4.svg)

##### 2.1.3.5 Test 5

![Scenario 1c tree test 5](delete.ts-images/2-1-3-5.svg)

##### 2.1.3.6 Test 6

![Scenario 1c tree test 6](delete.ts-images/2-1-3-6.svg)

##### 2.1.3.7 Test 7

![Scenario 1c tree test 7](delete.ts-images/2-1-3-7.svg)

#### 2.1.4 Scenario 1d: delete from a point in a node to another point in the node

##### 2.1.4.1 Test 1

![Scenario 1d tree test 1](delete.ts-images/2-1-4-1.svg)

##### 2.1.4.2 Test 2

![Scenario 1d tree test 2](delete.ts-images/2-1-4-2.svg)

##### 2.1.4.3 Test 3

![Scenario 1d tree test 3](delete.ts-images/2-1-4-3.svg)

##### 2.1.4.4 Test 4

![Scenario 1d tree test 4](delete.ts-images/2-1-4-4.svg)

##### 2.1.4.5 Test 5

![Scenario 1d tree test 5](delete.ts-images/2-1-4-5.svg)

##### 2.1.4.6 Test 6

![Scenario 1d tree test 6](delete.ts-images/2-1-4-6.svg)

##### 2.1.4.7 Test 7

![Scenario 1d tree test 7](delete.ts-images/2-1-4-7.svg)

### 2.2 Scenario 2: delete across multiple nodes

All of the tests for scenario 2 have the initial tree as specified below:

**Actual text**:

``` text
Do not go gentle into that good night,
Old age should burn and rave at close of day;
Rage, rage against the dying of the light.
```

**Buffers**:

0. "Do not go gentle into that good night,  
   Old age should burn and rage at close of shop;  
   Todo: Add the end of this stanza" _readonly_
1. "vdayRave, rave against the dying of the lightgg."

**Tree**:

![Scenario 2 base tree](reducer.ts-images/test-tree.svg)

Notes for the tests below:

- Nodes which are colored in have content deleted from them.
- The offsets are the offsets of the node within the content at that time. Offsets are not actually stored inside the piece table - they are calculated using `leftCharCount`, `leftLineFeedCount`, `length`, and `lineFeedCount`.
- The offsets shown in the second diagram after a deletion are the offsets of the retained characters inside the text content/page _before_ the deletion occurred.
- Deleted nodes have the color black - this was done to make it easier for testing.
- Sorry for mangling the poem.

#### 2.2.1 Scenario 2a: delete from the start of a node to the end of another node

##### 2.2.1.1 Test 1

![Scenario 2a test 1](delete.ts-images/2-2-1-1.svg)

##### 2.2.1.2 Test 2

![Scenario 2a test 2](delete.ts-images/2-2-1-2.svg)

##### 2.2.1.3 Test 3

![Scenario 2a test 3](delete.ts-images/2-2-1-3.svg)

##### 2.2.1.4 Test 4

![Scenario 2a test 4](delete.ts-images/2-2-1-4.svg)

##### 2.2.1.5 Test 5

![Scenario 2a test 5](delete.ts-images/2-2-1-5.svg)

##### 2.2.1.6 Test 6

![Scenario 2a test 6](delete.ts-images/2-2-1-6.svg)

##### 2.2.1.7 Test 7

![Scenario 2a test 7](delete.ts-images/2-2-1-7.svg)

##### 2.2.1.8 Test 8

![Scenario 2a test 8](delete.ts-images/2-2-1-8.svg)

#### 2.2.2 Scenario 2b: delete from the start of a node to a point in a node

##### 2.2.2.1 Test 1

![Scenario 2b test 1](delete.ts-images/2-2-2-1.svg)

##### 2.2.2.2 Test 2

![Scenario 2b test 2](delete.ts-images/2-2-2-2.svg)

##### 2.2.2.3 Test 3

![Scenario 2b test 3](delete.ts-images/2-2-2-3.svg)

##### 2.2.2.4 Test 4

![Scenario 2b test 4](delete.ts-images/2-2-2-4.svg)

#### 2.2.3 Scenario 2c: delete from a point in a node to the end of another node

##### 2.2.3.1 Test 1

![Scenario 2c test 1](delete.ts-images/2-2-3-1.svg)

##### 2.2.3.2 Test 2

![Scenario 2c test 2](delete.ts-images/2-2-3-2.svg)

##### 2.2.3.3 Test 3

![Scenario 2c test 3](delete.ts-images/2-2-3-3.svg)

##### 2.2.3.4 Test 4

![Scenario 2c test 4](delete.ts-images/2-2-3-4.svg)

##### 2.2.3.5 Test 5

![Scenario 2c test 5](delete.ts-images/2-2-3-5.svg)

##### 2.2.3.6 Test 6

![Scenario 2c test 6](delete.ts-images/2-2-3-6.svg)

#### 2.2.4 Scenario 2d: delete from a point in a node to a point in another node

##### 2.2.4.1 Test 1

![Scenario 2d test 1](delete.ts-images/2-2-4-1.svg)

##### 2.2.4.2 Test 2

![Scenario 2d test ](delete.ts-images/2-2-4-2.svg)

##### 2.2.4.3 Test 3

![Scenario 2d test 3](delete.ts-images/2-2-4-3.svg)

##### 2.2.4.4 Test 4

![Scenario 2d test 4](delete.ts-images/2-2-4-4.svg)

##### 2.2.4.5 Test 5

![Scenario 2d test 5](delete.ts-images/2-2-4-5.svg)
