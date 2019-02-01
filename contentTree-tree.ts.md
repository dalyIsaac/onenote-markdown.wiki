This module contains functions and objects which are not specific to either deletion or insertion of nodes/content, for the content tree.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Tests](#tests)
  - [1. `findNodeAtOffset`](#1-findnodeatoffset)
  - [2. `calculateLineFeedCount`](#2-calculatelinefeedcount)
  - [3. `calculateCharCount`](#3-calculatecharcount)
  - [4. `recomputeTreeMetadata`](#4-recomputetreemetadata)
    - [4.1 Add a node to the end](#41-add-a-node-to-the-end)
    - [4.2 Add a node in the middle](#42-add-a-node-in-the-middle)
  - [5. `getNodeContent`](#5-getnodecontent)
  - [6. `getContentBetweenOffsets`](#6-getcontentbetweenoffsets)

# Tests

The tree on which the tests runs on is:

![final tree](contentTree/tree.ts/final-tree.svg)

## 1. `findNodeAtOffset`

This function is used to find the node which contains a given logical offset.

For example, to find the node for offset `54`:

1. `Node 2` would have a `leftCharCount` of `31`, since the number of characters in the left subtree is `31`.
   1. Since `54 ≥ 31`, the desired node is not in the left subtree of the root `node 2`.
   2. Since `54 ≥ 31 + 11` (where `11` is the length of `node 2`), the desired node is not `node 2`.
   3. Thus, the desired node is in the right subtree of `node 2`.
2. `Node 6` would have a `leftCharCount` of `22`.
   1. Since `54 < 22 + (31 + 11)`, where `31 + 11` is the `nodeStartOffset`, the desired node is in the left subtree of `node 6`.
3. `Node 4` would have a `leftCharCount` of `10`.
   1. Since `54 ≥ 10 + (31 + 11)`, the desired node is not in the left subtree of `node 4`.
   2. Since `54 ≥ 10 + 2 + (31 + 11)`, the desired node is in `node 4`.
   3. Thus, the desired node is in the right subtree of `node 4`.
4. `Node 5` would have a `leftCharCount` of `0`.
   1. Since `54 ≥ 0 + (31 + 11 + 10 + 2)`, the desired node is not in the left subtree of `node 5`.
   2. Since `54 < 10 + (31 + 11 + 10 + 2)`, the desired node is `node 5`.

## 2. `calculateLineFeedCount`

This function is used to calculate the line feed count for a node and its subtrees.

For example, the result of `calculateLineFeedCount` on `node 2` would be `2`, since:

1. `lineFeedCount` of `node 2` is `0`
2. `leftLineFeedCount` of `node 2` is `2`
3. The result of `calculateLineFeedCount` on the right node of `node 2` is `0`.

Thus, `0 + 2 + 0 = 0`.

## 3. `calculateCharCount`

This function is used to calculate the character count for a node and its subtrees.

For example, the result of `calculateCharCount` on `node 2` would be `121`, since:

1. `length` of `node 2` is `11`
2. `leftCharCount` of `node 2` is `31
3. The result of `calculateCharCount` on the right node of `node 2` is `79`.

## 4. `recomputeTreeMetadata`

This function is used to recompute the tree metadata for a node's parents after an operation on a node.

### 4.1 Add a node to the end

In this test, `node 7` is "added" to the tree. Using `recomputeTreeMetadata` on `node 7` should result in no changes to the tree.

### 4.2 Add a node in the middle

In this test, `node 5` is "added" to the tree. Thus, the tree prior to `recomputeTreeMetadata` is:

![Tree before adding node 5](contentTree/tree.ts/4.2-tree-before.svg)

`Node 6` has a `leftCharCount` of `12`.

The tree after adding `node 5`, where `node 5` has a `lineFeedCount` of `5` is:

![final tree](contentTree/tree.ts/final-tree.svg)

`Node 6` will have a `leftLineFeedCount` which is `5`.

## 5. `getNodeContent`

This function is used to get the content of a node from the piece table.

`getNodeContent` is tested on the following tree:

![Tree for which `getNodeContent` is called on.](contentTree/delete.ts/test-tree.svg)

## 6. `getContentBetweenOffsets`

This function is used to get content from the piece table, for the region between the start and end offset.

`getContentBetweenOffsets` is tested on the following tree:

![Tree for which `getNodeContent` is called on.](contentTree/delete.ts/test-tree.svg)
