This module provides functions for interacting with a node in the red-black tree of the piece table.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.1 `getNodeContent`](#11-getnodecontent)
  - [1.2 `areTagEnds`](#12-aretagends)

# 1. Tests

## 1.1 `getNodeContent`

This function returns the content of each node.

**Actual text**:

``` text
Do not go gentle into that good night,
Old age should burn and rave at close of day;
Rage, rage against the dying of the light.
```

**Buffers**:

1. "Do not go gentle into that good night,  
   Old age should burn and rage at close of shop;  
   Todo: Add the end of this stanza" _readonly_
2. "vdayRave, rave against the dying of the lightgg."

**Tree**:

![Initial tree](node.ts-images/test-tree.svg)

## 1.2 `areTagEnds`

This function compares two nodes, and checks if they're a matching pair of start-end tags. It looks at:

- the `id` of the nodes
- the `tag` of the nodes

It also assumes that the first node is the start tag/node, and the second node is the end tag/node.
