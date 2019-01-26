This module provides functions and an interface definition for deleting string content from a page.

Deleting content from a page entails creating and modifying nodes inside a page's piece table. The source code for deleting nodes is based on both the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer) and [Introduction to Algorithms Third Edition by CLRS](https://labs.xjtudlc.com/labs/wldmt/reading%20list/books/Algorithms%20and%20optimization/Introduction%20to%20Algorithms.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Deletion model](#deletion-model)
  - [1. Deleting content](#1-deleting-content)
    - [1.1 Scenario 1: delete inside a single node](#11-scenario-1-delete-inside-a-single-node)
      - [1.1.1 Scenario 1a: delete from the start to the end of a node](#111-scenario-1a-delete-from-the-start-to-the-end-of-a-node)
        - [1.1.1.1 Test 1](#1111-test-1)
        - [1.1.1.2 Test 2](#1112-test-2)
        - [1.1.1.3 Test 3](#1113-test-3)
        - [1.1.1.3 Test 4](#1113-test-4)
      - [1.1.2 Scenario 1b: delete from the start of a node to a point in the node](#112-scenario-1b-delete-from-the-start-of-a-node-to-a-point-in-the-node)
        - [1.1.2.1 Test 1](#1121-test-1)
        - [1.1.2.2 Test 2](#1122-test-2)
        - [1.1.2.2 Test 3](#1122-test-3)
        - [1.1.2.2 Test 4](#1122-test-4)
        - [1.1.2.2 Test 5](#1122-test-5)
        - [1.1.2.2 Test 6](#1122-test-6)
      - [1.1.3 Scenario 1c: delete from a point in a node to the end of the node](#113-scenario-1c-delete-from-a-point-in-a-node-to-the-end-of-the-node)
        - [1.1.3.1 Test 1](#1131-test-1)
        - [1.1.3.2 Test 2](#1132-test-2)
        - [1.1.3.3 Test 3](#1133-test-3)
        - [1.1.3.4 Test 4](#1134-test-4)
        - [1.1.3.5 Test 5](#1135-test-5)
        - [1.1.3.6 Test 6](#1136-test-6)
        - [1.1.3.7 Test 7](#1137-test-7)
      - [1.1.4 Scenario 1d: delete from a point in a node to another point in the node](#114-scenario-1d-delete-from-a-point-in-a-node-to-another-point-in-the-node)
        - [1.1.4.1 Test 1](#1141-test-1)
        - [1.1.4.2 Test 2](#1142-test-2)
        - [1.1.4.3 Test 3](#1143-test-3)
        - [1.1.4.4 Test 4](#1144-test-4)
        - [1.1.4.5 Test 5](#1145-test-5)
        - [1.1.4.6 Test 6](#1146-test-6)
        - [1.1.4.7 Test 7](#1147-test-7)
    - [1.2 Scenario 2: delete across multiple nodes](#12-scenario-2-delete-across-multiple-nodes)
      - [1.2.1 Scenario 2a: delete from the start of a node to the end of another node](#121-scenario-2a-delete-from-the-start-of-a-node-to-the-end-of-another-node)
        - [1.2.1.1 Test 1](#1211-test-1)
        - [1.2.1.2 Test 2](#1212-test-2)
        - [1.2.1.3 Test 3](#1213-test-3)
        - [1.2.1.4 Test 4](#1214-test-4)
        - [1.2.1.5 Test 5](#1215-test-5)
        - [1.2.1.6 Test 6](#1216-test-6)
        - [1.2.1.7 Test 7](#1217-test-7)
        - [1.2.1.8 Test 8](#1218-test-8)
      - [1.2.2 Scenario 2b: delete from the start of a node to a point in a node](#122-scenario-2b-delete-from-the-start-of-a-node-to-a-point-in-a-node)
        - [1.2.2.1 Test 1](#1221-test-1)
        - [1.2.2.2 Test 2](#1222-test-2)
        - [1.2.2.3 Test 3](#1223-test-3)
        - [1.2.2.4 Test 4](#1224-test-4)
      - [1.2.3 Scenario 2c: delete from a point in a node to the end of another node](#123-scenario-2c-delete-from-a-point-in-a-node-to-the-end-of-another-node)
        - [1.2.3.1 Test 1](#1231-test-1)
        - [1.2.3.2 Test 2](#1232-test-2)
        - [1.2.3.3 Test 3](#1233-test-3)
        - [1.2.3.4 Test 4](#1234-test-4)
        - [1.2.3.5 Test 5](#1235-test-5)
        - [1.2.3.6 Test 6](#1236-test-6)
      - [1.2.4 Scenario 2d: delete from a point in a node to a point in another node](#124-scenario-2d-delete-from-a-point-in-a-node-to-a-point-in-another-node)
        - [1.2.4.1 Test 1](#1241-test-1)
        - [1.2.4.2 Test 2](#1242-test-2)
        - [1.2.4.3 Test 3](#1243-test-3)
        - [1.2.4.4 Test 4](#1244-test-4)
        - [1.2.4.5 Test 5](#1245-test-5)

# Deletion model

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

## 1. Deleting content

The implementation for inserting content relies on a custom model. There are eight scenarios for deletion.

### 1.1 Scenario 1: delete inside a single node

#### 1.1.1 Scenario 1a: delete from the start to the end of a node

##### 1.1.1.1 Test 1

![Scenario 1a tree test 1](contentTree/delete.ts/2-1-1-1.svg)

##### 1.1.1.2 Test 2

![Scenario 1a tree test 2](contentTree/delete.ts/2-1-1-2.svg)

##### 1.1.1.3 Test 3

![Scenario 1a tree test 3](contentTree/delete.ts/2-1-1-3.svg)

##### 1.1.1.3 Test 4

![Scenario 1a tree test 4](contentTree/delete.ts/2-1-1-4.svg)

#### 1.1.2 Scenario 1b: delete from the start of a node to a point in the node

##### 1.1.2.1 Test 1

![Scenario 1b tree test 1](contentTree/delete.ts/2-1-2-1.svg)

##### 1.1.2.2 Test 2

![Scenario 1b tree test 2](contentTree/delete.ts/2-1-2-2.svg)

##### 1.1.2.2 Test 3

![Scenario 1b tree test 3](contentTree/delete.ts/2-1-2-3.svg)

##### 1.1.2.2 Test 4

![Scenario 1b tree test 4](contentTree/delete.ts/2-1-2-4.svg)

##### 1.1.2.2 Test 5

![Scenario 1b tree test 5](contentTree/delete.ts/2-1-2-5.svg)

##### 1.1.2.2 Test 6

![Scenario 1b tree test 6](contentTree/delete.ts/2-1-2-6.svg)

#### 1.1.3 Scenario 1c: delete from a point in a node to the end of the node

##### 1.1.3.1 Test 1

![Scenario 1c tree test 1](contentTree/delete.ts/2-1-3-1.svg)

##### 1.1.3.2 Test 2

![Scenario 1c tree test 2](contentTree/delete.ts/2-1-3-2.svg)

##### 1.1.3.3 Test 3

![Scenario 1c tree test 3](contentTree/delete.ts/2-1-3-3.svg)

##### 1.1.3.4 Test 4

![Scenario 1c tree test 4](contentTree/delete.ts/2-1-3-4.svg)

##### 1.1.3.5 Test 5

![Scenario 1c tree test 5](contentTree/delete.ts/2-1-3-5.svg)

##### 1.1.3.6 Test 6

![Scenario 1c tree test 6](contentTree/delete.ts/2-1-3-6.svg)

##### 1.1.3.7 Test 7

![Scenario 1c tree test 7](contentTree/delete.ts/2-1-3-7.svg)

#### 1.1.4 Scenario 1d: delete from a point in a node to another point in the node

##### 1.1.4.1 Test 1

![Scenario 1d tree test 1](contentTree/delete.ts/2-1-4-1.svg)

##### 1.1.4.2 Test 2

![Scenario 1d tree test 2](contentTree/delete.ts/2-1-4-2.svg)

##### 1.1.4.3 Test 3

![Scenario 1d tree test 3](contentTree/delete.ts/2-1-4-3.svg)

##### 1.1.4.4 Test 4

![Scenario 1d tree test 4](contentTree/delete.ts/2-1-4-4.svg)

##### 1.1.4.5 Test 5

![Scenario 1d tree test 5](contentTree/delete.ts/2-1-4-5.svg)

##### 1.1.4.6 Test 6

![Scenario 1d tree test 6](contentTree/delete.ts/2-1-4-6.svg)

##### 1.1.4.7 Test 7

![Scenario 1d tree test 7](contentTree/delete.ts/2-1-4-7.svg)

### 1.2 Scenario 2: delete across multiple nodes

All of the tests for scenario 2 have the initial tree as specified below:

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

![Scenario 2 base tree](contentTree/delete.ts/test-tree.svg)

Notes for the tests below:

- Nodes which are colored in have content deleted from them.
- The offsets are the offsets of the node within the content at that time. Offsets are not actually stored inside the piece table - they are calculated using `leftCharCount`, `leftLineFeedCount`, `length`, and `lineFeedCount`.
- The offsets shown in the second diagram after a deletion are the offsets of the retained characters inside the text content/page _before_ the deletion occurred.
- Deleted nodes have the color black - this was done to make it easier for testing.
- Sorry for mangling the poem.

#### 1.2.1 Scenario 2a: delete from the start of a node to the end of another node

##### 1.2.1.1 Test 1

![Scenario 2a test 1](contentTree/delete.ts/2-2-1-1.svg)

##### 1.2.1.2 Test 2

![Scenario 2a test 2](contentTree/delete.ts/2-2-1-2.svg)

##### 1.2.1.3 Test 3

![Scenario 2a test 3](contentTree/delete.ts/2-2-1-3.svg)

##### 1.2.1.4 Test 4

![Scenario 2a test 4](contentTree/delete.ts/2-2-1-4.svg)

##### 1.2.1.5 Test 5

![Scenario 2a test 5](contentTree/delete.ts/2-2-1-5.svg)

##### 1.2.1.6 Test 6

![Scenario 2a test 6](contentTree/delete.ts/2-2-1-6.svg)

##### 1.2.1.7 Test 7

![Scenario 2a test 7](contentTree/delete.ts/2-2-1-7.svg)

##### 1.2.1.8 Test 8

![Scenario 2a test 8](contentTree/delete.ts/2-2-1-8.svg)

#### 1.2.2 Scenario 2b: delete from the start of a node to a point in a node

##### 1.2.2.1 Test 1

![Scenario 2b test 1](contentTree/delete.ts/2-2-2-1.svg)

##### 1.2.2.2 Test 2

![Scenario 2b test 2](contentTree/delete.ts/2-2-2-2.svg)

##### 1.2.2.3 Test 3

![Scenario 2b test 3](contentTree/delete.ts/2-2-2-3.svg)

##### 1.2.2.4 Test 4

![Scenario 2b test 4](contentTree/delete.ts/2-2-2-4.svg)

#### 1.2.3 Scenario 2c: delete from a point in a node to the end of another node

##### 1.2.3.1 Test 1

![Scenario 2c test 1](contentTree/delete.ts/2-2-3-1.svg)

##### 1.2.3.2 Test 2

![Scenario 2c test 2](contentTree/delete.ts/2-2-3-2.svg)

##### 1.2.3.3 Test 3

![Scenario 2c test 3](contentTree/delete.ts/2-2-3-3.svg)

##### 1.2.3.4 Test 4

![Scenario 2c test 4](contentTree/delete.ts/2-2-3-4.svg)

##### 1.2.3.5 Test 5

![Scenario 2c test 5](contentTree/delete.ts/2-2-3-5.svg)

##### 1.2.3.6 Test 6

![Scenario 2c test 6](contentTree/delete.ts/2-2-3-6.svg)

#### 1.2.4 Scenario 2d: delete from a point in a node to a point in another node

##### 1.2.4.1 Test 1

![Scenario 2d test 1](contentTree/delete.ts/2-2-4-1.svg)

##### 1.2.4.2 Test 2

![Scenario 2d test ](contentTree/delete.ts/2-2-4-2.svg)

##### 1.2.4.3 Test 3

![Scenario 2d test 3](contentTree/delete.ts/2-2-4-3.svg)

##### 1.2.4.4 Test 4

![Scenario 2d test 4](contentTree/delete.ts/2-2-4-4.svg)

##### 1.2.4.5 Test 5

![Scenario 2d test 5](contentTree/delete.ts/2-2-4-5.svg)
