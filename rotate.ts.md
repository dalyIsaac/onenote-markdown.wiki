As stated in [Introduction to Algorithms Third Edition by CLRS](https://labs.xjtudlc.com/labs/wldmt/reading%20list/books/Algorithms%20and%20optimization/Introduction%20to%20Algorithms.pdf), `leftRotate` and `rightRotate` are used to modify the tree to ensure that the properties of a red-black tree are adhered to.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Tests](#tests)
  - [1. Content nodes](#1-content-nodes)
    - [1.1 Left rotate](#11-left-rotate)
      - [1.1.1 One node case](#111-one-node-case)
      - [1.1.2 Simple case](#112-simple-case)
      - [1.1.3 Complex case](#113-complex-case)
    - [1.2 Right rotate](#12-right-rotate)
      - [1.2.1 One node case](#121-one-node-case)
      - [1.2.2 Simple case](#122-simple-case)
      - [1.2.3 Complex case](#123-complex-case)
  - [2. Structure nodes](#2-structure-nodes)
    - [2.1 Left rotate complex case](#21-left-rotate-complex-case)
    - [2.2 Right rotate complex case](#22-right-rotate-complex-case)

This module provides the `leftRotate` and `rightRotate` functions.

# Tests

Note: The tests contain the full metadata for the nodes. Node numbers are also contained within the `buffer` property, as the `buffers` array is not being used in these tests.

## 1. Content nodes

### 1.1 Left rotate

#### 1.1.1 One node case

![Left rotate - one node tree](rotate.ts-images/left-one-node.svg)

#### 1.1.2 Simple case

![Left rotate - simple tree](rotate.ts-images/left-simple-tree.svg)

#### 1.1.3 Complex case

![Left rotate - complex tree](rotate.ts-images/left-complex-tree.svg)

### 1.2 Right rotate

#### 1.2.1 One node case

![Right rotate - one node tree](rotate.ts-images/right-one-node.svg)

#### 1.2.2 Simple case

![Right rotate - simple tree](rotate.ts-images/right-simple-tree.svg)

#### 1.2.3 Complex case

![Right rotate - complex tree](rotate.ts-images/right-complex-tree.svg)

## 2. Structure nodes

To avoid duplicating tests, only the **complex cases** are tested for structure nodes.

### 2.1 Left rotate complex case

![Left rotate - complex tree](rotate.ts-images/left-complex-tree.svg)

### 2.2 Right rotate complex case

![Right rotate - complex tree](rotate.ts-images/right-complex-tree.svg)
