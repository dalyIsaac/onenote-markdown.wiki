As stated in [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/2017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf), `leftRotate` and `rightRotate` are used to modify the tree to ensure that the properties of a red-black tree are adhered to.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Tests](#tests)
  - [1 Left rotate](#1-left-rotate)
    - [1.1 One node case](#11-one-node-case)
    - [1.2 Simple case](#12-simple-case)
    - [1.3 Complex case](#13-complex-case)
  - [2 Right rotate](#2-right-rotate)
    - [2.1 One node case](#21-one-node-case)
    - [2.2 Simple case](#22-simple-case)
    - [2.3 Complex case](#23-complex-case)

This module provides the `leftRotate` and `rightRotate` functions.

# Tests

Note: The tests contain the full metadata for the nodes. Node numbers are also contained within the `buffer` property, as the `buffers` array is not being used in these tests.

## 1. Left rotate

### 1.1 One node case

![Left rotate - one node tree](rotate.ts-images/left-one-node.svg)

### 1.2 Simple case

![Left rotate - simple tree](rotate.ts-images/left-simple-tree.svg)

### 1.3 Complex case

![Left rotate - complex tree](rotate.ts-images/left-complex-tree.svg)

## 2. Right rotate

### 2.1 One node case

![Right rotate - one node tree](rotate.ts-images/right-one-node.svg)

### 2.2 Simple case

![Right rotate - simple tree](rotate.ts-images/right-simple-tree.svg)

### 2.3 Complex case

![Right rotate - complex tree](rotate.ts-images/right-complex-tree.svg)
