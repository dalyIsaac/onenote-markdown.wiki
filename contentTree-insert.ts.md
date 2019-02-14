This module provides functions and an interface definition for inserting string content into a page.

Inserting content into a page entails creating and modifying nodes inside a page's piece table. The source code for inserting nodes is based on both the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer) and [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/1017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Insertion model](#1-insertion-model)
  - [1.1 Scenario 1: insertion at the end of the previously inserted into node](#11-scenario-1-insertion-at-the-end-of-the-previously-inserted-into-node)
    - [1.1.1 Test](#111-test)
  - [1.2 Scenario 2: insertion at the end of the previous inserted into node](#12-scenario-2-insertion-at-the-end-of-the-previous-inserted-into-node)
    - [1.2.1 Test](#121-test)
  - [1.3 Scenario 3: insertion at the end of a node](#13-scenario-3-insertion-at-the-end-of-a-node)
    - [1.3.1 Test 1](#131-test-1)
    - [1.3.2 Test 2](#132-test-2)
  - [1.4 Scenario 4: insertion at the end of the previous inserted into node](#14-scenario-4-insertion-at-the-end-of-the-previous-inserted-into-node)
    - [1.4.1 Test 1](#141-test-1)
    - [1.4.2 Test 2](#142-test-2)
  - [1.5 Scenario 5: insertion at the start of the content](#15-scenario-5-insertion-at-the-start-of-the-content)
    - [1.5.1 Test](#151-test)
  - [1.6 Scenario 6: insertion at the start of the content](#16-scenario-6-insertion-at-the-start-of-the-content)
    - [1.6.1 Test 1](#161-test-1)
    - [1.6.2 Test 2](#162-test-2)
    - [1.6.3 Test 3](#163-test-3)
  - [1.7 Scenario 7: insertion inside a node](#17-scenario-7-insertion-inside-a-node)
    - [1.7.1 Test 1](#171-test-1)
    - [1.7.2 Test 2](#172-test-2)
      - [Insertion 1](#insertion-1)
      - [Insertion 2](#insertion-2)
      - [Insertion 3](#insertion-3)
  - [1.8 Scenario 8: insertion inside a node](#18-scenario-8-insertion-inside-a-node)
    - [1.8.1 Test 1](#181-test-1)
    - [1.8.2 Test 2](#182-test-2)
  - [1.9 Scenario 9: insert a node into an empty tree](#19-scenario-9-insert-a-node-into-an-empty-tree)
  - [1.10 Ensures that the parent structure node's length gets increased](#110-ensures-that-the-parent-structure-nodes-length-gets-increased)

# 1. Insertion model

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

The implementation for inserting content relies on a custom model. There are eight scenarios for insertion.

## 1.1 Scenario 1: insertion at the end of the previously inserted into node

```TypeScript
export interface PageContent {
  ...
  /**
   * The index of the last node which had content inserted into it.
   * `null` if another operation which wasn't an insert was performed.
   */
  previouslyInsertedNodeIndex: number | null;

  /**
   * The logical offset of the last node which had content inserted into it.
   * `null` if another operation which wasn't an insert was performed.
   */
  previouslyInsertedNodeOffset: number | null;
  ...
}
```

**Offset**: the desired offset is the `previous node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Append** to the previous node
- **Append** to the last buffer

### 1.1.1 Test

**Tree**:

![1.1.1 test initial tree](contentTree/insert.ts/1.1.1-tree.svg)

**Buffers**:

1. `"a _ _ _ _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert "b" at offset `1`**.

**Resulting tree**:

![1.1.1 test resulting final tree](contentTree/insert.ts/1.1.1-final-tree.svg)

**Resulting buffers**:

0. `"a b _ _ _ _ _ _"`

## 1.2 Scenario 2: insertion at the end of the previous inserted into node

**Offset**: the desired offset is the `previous node's offset + length + 1`.  
**Buffer size**: the new content _**cannot**_ fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Create** a new buffer

### 1.2.1 Test

**Tree**:

![1.2.1 test initial tree](contentTree/insert.ts/1.2.1-tree.svg)

**Buffers**:

0. `"a b c \n d`

**Max buffer length**: 5

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert "ef" at offset `5`**.

**Resulting tree**:

![1.2.1 test resulting final tree](contentTree/insert.ts/1.2.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d`
1. `"e f _ _ _"`

## 1.3 Scenario 3: insertion at the end of a node

**Offset**: the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Append** to the last buffer

### 1.3.1 Test 1

**Tree**:

![1.3.1 test initial tree](contentTree/insert.ts/1.3.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nk"` at offset 2**.

**Resulting tree**:

![1.3.1 test resulting final tree](contentTree/insert.ts/1.3.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d \_ \_ \_"` _readonly_
1. `"e f g h i j \n k"`

### 1.3.2 Test 2

**Tree**:

![1.3.2 test initial tree](contentTree/insert.ts/1.3.2-tree.svg)

**Buffers**:

0.  `"a b c \n d _ _ _"` _readonly_
1.  `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nk"` at offset 9**.

**Resulting tree**:

![1.3.2 test resulting final tree](contentTree/insert.ts/1.3.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d \_ \_ \_"` _readonly_
1. `"e f g h i j \n k"`

## 1.4 Scenario 4: insertion at the end of the previous inserted into node

Option 1:

**Offset**: the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content _**cannot**_ fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Option 2:

**Offset**: the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer _**cannot be appended to.**_

Operations performed:

- **Create** a new node
- **Create** a new buffer

### 1.4.1 Test 1

**Tree**:

![1.4.1 test initial tree](contentTree/insert.ts/1.4.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl"` at offset 2.**

**Resulting tree**:

![1.4.1 test resulting final tree](contentTree/insert.ts/1.4.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`
2. `"i j \n k l _ _ _"`

### 1.4.2 Test 2

**Tree**:

![1.4.2 test initial tree](contentTree/insert.ts/1.4.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ef"` at offset 5.**

**Resulting tree**:

![1.4.2 test resulting final tree](contentTree/insert.ts/1.4.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h i j \n k"`

## 1.5 Scenario 5: insertion at the start of the content

**Offset**: there does not exist a node such that the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Append** to the last buffer

### 1.5.1 Test

**Tree**:

![1.5.1 test initial tree](contentTree/insert.ts/1.5.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f _ _ _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"gh\nij"` at offset 0.**

**Resulting tree**:

![1.5.1 test resulting final tree](contentTree/insert.ts/1.5.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h \n i j _"`

## 1.6 Scenario 6: insertion at the start of the content

Option 1:

**Offset**: there does not exist a node such that the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content _**cannot fit inside the last buffer.**_  
**Buffer appendability**: the last buffer can be appended to.

Option 2:

**Offset**: there does not exist a node such that the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer _**cannot be appended to**_.

Operations performed:

- **Create** a new node
- **Create** a new buffer

### 1.6.1 Test 1

**Tree**:

![1.6.1 test initial tree](contentTree/insert.ts/1.6.1-tree.svg)

**Buffers**:

0.`"a b c \n d e f _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"gh\nij"` at offset 0.**

**Resulting tree**:

![1.6.1 test resulting final tree](contentTree/insert.ts/1.6.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f _"`
1. `"g h \n i j _ _ _"`

### 1.6.2 Test 2

**Tree**

![1.6.2 test initial tree](contentTree/insert.ts/1.6.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ef"` at offset 0.**

**Resulting tree**:

![1.6.2 test resulting final tree](contentTree/insert.ts/1.6.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f _ _ _ _ _ _"`

### 1.6.3 Test 3

This test addresses a bug discovered during the testing of the markdown editor.

The following HTML renders to the markdown:

``` HTML
<span editornodetype="MarkdownStyling">_</span>
<span editornodetype="Styling" style="font-style:italic">
  <span offset={178} editornodetype="Content">Quote</span>
</span>
```

``` markdown
_Quote_
```

In such cases, inserting content between `"_"` and `"Q"` would require inserting the content such that the result is:

``` HTML
<span editornodetype="MarkdownStyling">_</span>
<span editornodetype="Styling" style="font-style:italic">
  <span offset={178} editornodetype="Content">a</span>
  <span offset={179} editornodetype="Content">Quote</span>
</span>
```

for the markdown

``` markdown
_aQuote_
```

However, the behaviour present at the time meant that the following would occur:

``` HTML
<span offset={178} editornodetype="Content">a</span>
<span editornodetype="MarkdownStyling">_</span>
<span editornodetype="Styling" style="font-style:italic">
  <span offset={179} editornodetype="Content">Quote</span>
</span>
```

for the markdown

``` markdown
a_Quote_
```

Purely based on the offset of the content, `"a"` was inserted at the correct location. To prevent this, code was implemented to:

1. Detect if the node prior (`<span editornodetype="MarkdownStyling">_</span>`) to the node which contains the desired offset (`<span offset={179} editornodetype="Content">Quote</span>`) has a `editornodetype` attribute which is not `EditorNodeType.Content` or `EditorNodeType.Sentinel`.
2. If the node prior is not `EditorNodeType.Content` or `EditorNodeType.Sentinel`, then insert **immediately after** the prior node.

This led to the discovery of a case where the existing functionality to insert a node after a specific node was flawed. The proper behaviour is as below:

**Inserting a node after the root leads to the node being placed on the left of the next node.**

![Inserting a node after the root leads to the node being placed on the left of the next node.](./contentTree/insert.ts/1.6.3-next-is-left.svg)

**Inserting a node after the root leads to the node being placed on the right of the node to insert after.**

![Inserting a node after the root leads to the node being placed on the right of the node to insert after.](./contentTree/insert.ts/1.6.3-next-is-right.svg)

The test is as follows:

Text is inserted between `"_"` and `"Quote"`, as seen below:

_Before_:

![Before inserting content](./contentTree/insert.ts/1.6.3-before.jpg)

_After__:

![After inserting content](./contentTree/insert.ts/1.6.3-after.jpg)

## 1.7 Scenario 7: insertion inside a node

**Offset**: `node's offset ≤ offset ≤ node's offset + length`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Split** the node into two
- **Create** a new node
- **Append** to the previous buffer

Steps:

Get the second section of the original node.

1. Remove the second section of the original node.
2. Insert the second half of the original node into the tree/piece table.
3. Insert the new content into the tree/piece table.

### 1.7.1 Test 1

**Tree**:

![1.7.1 test initial tree](contentTree/insert.ts/1.7.1-tree.svg)

**Buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl"` at offset 5.**

**Resulting tree**:

![1.7.1 test resulting final tree](contentTree/insert.ts/1.7.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f g h i j \n k l _ _"`

### 1.7.2 Test 2

This test addresses a bug discovered during the testing of the markdown editor. The prior behaviour for inserting content into a node was to:

1. Split the nodes.
2. Replace the old node with the first new sub-node.
3. Insert the second new sub-node into the red-black tree.
4. Insert the new content into the red-black tree.

Sometimes, splitting a node would cause the `leftCharCount` and `leftLineFeedCount` of the parent nodes to be incorrect. This would typically occur when insertions had prior to the current insertion (the insertions were also prior to the current insertion location).

Original output:

![Screenshot of the original text](./contentTree/insert.ts/1.7.2-original_text.jpg)

#### Insertion 1

Insert `"a"` into `line: 0, column: 1`.

![Screenshot of the text after the first insertion](./contentTree/insert.ts/1.7.2-insertion1.jpg)

#### Insertion 2

Insert `"a"` into `line: 1, column: 1`.

![Screenshot of the text after the second insertion](./contentTree/insert.ts/1.7.2-insertion2.jpg)

#### Insertion 3

Insert `"a"` into `line: 2, column: 1`.

![Screenshot of the text after the third insertion](./contentTree/insert.ts/1.7.2-insertion3.jpg)

A typical failure looks like:

![Screenshot of a typical failure after the third insertion](./contentTree/insert.ts/1.7.2-insertion3-failure.jpg)

## 1.8 Scenario 8: insertion inside a node

Option 1:

**Offset**: `node's offset ≤ offset ≤ node's offset + length`.  
**Buffer size**: the new content _**cannot fit inside the last buffer**_.  
**Buffer appendability**: the last buffer can be appended to.

Option 2:

**Offset**: `node's offset ≤ offset ≤ node's offset + length`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer _**cannot be appended to**_.

- **Split** the node into two
- **Create** a new node
- **Create** a new buffer

Steps:

Get the second section of the original node.

1. Remove the second section of the original node.
2. Insert the second half of the original node into the tree/piece table.
3. Insert the new content into the tree/piece table.

### 1.8.1 Test 1

**Tree**:

![1.8.1 test initial tree](contentTree/insert.ts/1.8.1-tree.svg)

**Buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`

**Max buffer length**: 16

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl\nmn"` at offset 8.**

**Resulting tree**:

![1.8.1 test resulting final tree](contentTree/insert.ts/1.8.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`
1. `"i j \n k l \n m n _ _ _ _ _ _ _ _"`

### 1.8.2 Test 2

**Tree**:

![1.8.2 test initial tree](contentTree/insert.ts/1.8.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: null`  
`previouslyInsertedNodeOffset: null`

**Insert `"ef"` att offset 1.**

**Resulting tree**:

![1.8.2 test resulting final tree](contentTree/insert.ts/1.8.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"b c \n d _ _ _ _"`

## 1.9 Scenario 9: insert a node into an empty tree

Ensures that a node can be inserted into an empty tree.

The resulting tree is:

![1.9 resulting final tree after inserting a node into an empty tree](contentTree/insert.ts/1.9-final-tree.svg)

## 1.10 Ensures that the parent structure node's length gets increased

When inserting content into the tree, the `StructureNode` which contains the new content should have it's length updated. This test is based on [Test 1.3](#13-scenario-3-insertion-at-the-end-of-a-node).
