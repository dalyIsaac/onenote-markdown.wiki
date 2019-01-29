This module provides functions and an interface definition for inserting string content into a page.

This implementation of inserting nodes is based on [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/1017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.1 Less than insertion - left side](#11-less-than-insertion---left-side)
  - [1.2 Less than insertion - right side](#12-less-than-insertion---right-side)
  - [1.3 Greater than insertion](#13-greater-than-insertion)
  - [1.4 Insert the root of the tree](#14-insert-the-root-of-the-tree)

# 1. Tests

## 1.1 Less than insertion - left side

![Insertion test case for less than, with the insertion occuring on the left.](structureTree/insert.ts/1.1-less-than-left.svg)

## 1.2 Less than insertion - right side

![Insertion test case for less than, with the insertion occuring on the right.](structureTree/insert.ts/1.2-less-than-right.svg)

## 1.3 Greater than insertion

![Insertion test case for greater than](structureTree/insert.ts/1.3-greater-than.svg)

## 1.4 Insert the root of the tree

This test case ensures that a node can be inserted into an empty tree. Prior to insertion the `root` of the tree is `-1`, or `EMPTY_TREE_ROOT`. After insertion, it becomes `1`.

After insertion, the tree will look like:

![Tree after insertion](tree/insert.ts/1.3-insert-root.svg)