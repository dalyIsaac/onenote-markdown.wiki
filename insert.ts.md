This module provides functions and an interface definition for inserting string content into a page.

Inserting content into a page entails creating and modifying nodes inside a page's piece table. The souce code for inserting nodes is based on both the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer) and [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/2017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Insertion model](#insertion-model)
  - [1. Inserting nodes](#1-inserting-nodes)
    - [1.1 Red uncle cases](#11-red-uncle-cases)
      - [1.1.1 Right red uncle case](#111-right-red-uncle-case)
      - [1.1.2 Left red uncle case](#112-left-red-uncle-case)
    - [1.2 Black uncle cases](#12-black-uncle-cases)
      - [1.2.1 Left left case](#121-left-left-case)
      - [1.2.2 Left right case](#122-left-right-case)
      - [1.2.3 Right right case](#123-right-right-case)
      - [1.2.4 Right left case](#124-right-left-case)
  - [1.3 The inserted node is the root](#13-the-inserted-node-is-the-root)
  - [2. Inserting content](#2-inserting-content)
    - [2.1 Scenario 1: insertion at the end of the previously inserted into node](#21-scenario-1-insertion-at-the-end-of-the-previously-inserted-into-node)
      - [2.1.1 Test](#211-test)
    - [2.2 Scenario 2: insertion at the end of the previous inserted into node](#22-scenario-2-insertion-at-the-end-of-the-previous-inserted-into-node)
      - [2.2.1 Test](#221-test)
    - [2.3 Scenario 3: insertion at the end of a node](#23-scenario-3-insertion-at-the-end-of-a-node)
      - [2.3.1 Test 1](#231-test-1)
      - [2.3.2 Test 2](#232-test-2)
    - [2.4 Scenario 4: insertion at the end of the previous inserted into node](#24-scenario-4-insertion-at-the-end-of-the-previous-inserted-into-node)
      - [2.4.1 Test 1](#241-test-1)
      - [2.4.2 Test 2](#242-test-2)
    - [2.5 Scenario 5: insertion at the start of the content](#25-scenario-5-insertion-at-the-start-of-the-content)
      - [2.5.1 Test](#251-test)
    - [2.6 Scenario 6: insertion at the start of the content](#26-scenario-6-insertion-at-the-start-of-the-content)
      - [2.6.1 Test 1](#261-test-1)
      - [2.6.2 Test 2](#262-test-2)
      - [2.6.3 Test 3](#263-test-3)
    - [2.7 Scenario 7: insertion inside a node](#27-scenario-7-insertion-inside-a-node)
      - [2.7.1 Test 1](#271-test-1)
      - [2.7.2 Test 2](#272-test-2)
        - [Insertion 1](#insertion-1)
        - [Insertion 2](#insertion-2)
        - [Insertion 3](#insertion-3)
    - [2.8 Scenario 8: insertion inside a node](#28-scenario-8-insertion-inside-a-node)
      - [2.8.1 Test 1](#281-test-1)
      - [2.8.2 Test 2](#282-test-2)

# Insertion model

_Note: The trees shown below include the full set of metadata in the tests themselves, but are left out of the diagrams._

## 1. Inserting nodes

Inserting nodes is straightforward, and is an implementation of the red-black `insert` and `insert-fix` functions. These tests ensure that all of the different cases for `fixInsert` are covered.
Test cases are based on [Red-Black Tree | Set 2 (Insert) by GeeksforGeeks](https://www.geeksforgeeks.org/red-black-tree-set-2-insert/).

`fixInsert` (or `insert-fix`) are used to restore the following properties of a red-black tree:

- Property 2: **the root must be black** (this can occur when the inserted node is the root).
- Property 4: **the inserted node's parent is red**

### 1.1 Red uncle cases

1. Change color of `p` and `u` as `Color.Black`.
2. Change color of `g` as `Color.Red`.
3. Recur for `g`.

The node `4` is the newly inserted node.

#### 1.1.1 Right red uncle case

![Right red uncle case](insert.ts-images/1.1.1-right-red-uncle.svg)

#### 1.1.2 Left red uncle case

![Left red uncle case](insert.ts-images/1.1.2-left-red-uncle.svg)

### 1.2 Black uncle cases

The node `x` is the newly inserted node.

#### 1.2.1 Left left case

1. Right rotate `g`
2. Swap colors of `g` and `p`

![Left left black uncle case](insert.ts-images/1.2.1-left-left.svg)

#### 1.2.2 Left right case

1. Left rotate `g`
2. Apply left left case

![Left right black uncle case](insert.ts-images/1.2.2-left-right.svg)

#### 1.2.3 Right right case

1. Left rotate `g`
2. Swap colors of `g` and `p`

![Right right black uncle case](insert.ts-images/1.2.3-right-right.svg)

#### 1.2.4 Right left case

1. Right rotate `p`
2. Apply right right case

![Right left black uncle case](insert.ts-images/1.2.4-right-left.svg)

## 1.3 The inserted node is the root

![The inserted node is the root](insert.ts-images/1.3-insert-root.svg)

## 2. Inserting content

The implementation for inserting content relies on a custom model. There are eight scenarios for insertion.

### 2.1 Scenario 1: insertion at the end of the previously inserted into node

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

#### 2.1.1 Test

**Tree**:

![2.1.1 test initial tree](insert.ts-images/2.1.1-tree.svg)

**Buffers**:

1. `"a _ _ _ _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert "b" at offset `1`**.

**Resulting tree**:

![2.1.1 test resulting final tree](insert.ts-images/2.1.1-final-tree.svg)

**Resulting buffers**:

0. `"a b _ _ _ _ _ _"`

### 2.2 Scenario 2: insertion at the end of the previous inserted into node

**Offset**: the desired offset is the `previous node's offset + length + 1`.  
**Buffer size**: the new content _**cannot**_ fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Create** a new buffer

#### 2.2.1 Test

**Tree**:

![2.2.1 test initial tree](insert.ts-images/2.2.1-tree.svg)

**Buffers**:

0. `"a b c \n d`

**Max buffer length**: 5

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert "ef" at offset `5`**.

**Resulting tree**:

![2.2.1 test resulting final tree](insert.ts-images/2.2.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d`
1. `"e f _ _ _"`

### 2.3 Scenario 3: insertion at the end of a node

**Offset**: the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Append** to the last buffer

#### 2.3.1 Test 1

**Tree**:

![2.3.1 test initial tree](insert.ts-images/2.3.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nk"` at offset 2**.

**Resulting tree**:

![2.3.1 test resulting final tree](insert.ts-images/2.3.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d \_ \_ \_"` _readonly_
1. `"e f g h i j \n k"`

#### 2.3.2 Test 2

**Tree**:

![2.3.2 test initial tree](insert.ts-images/2.3.2-tree.svg)

**Buffers**:

0.  `"a b c \n d _ _ _"` _readonly_
1.  `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nk"` at offset 9**.

**Resulting tree**:

![2.3.2 test resulting final tree](insert.ts-images/2.3.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d \_ \_ \_"` _readonly_
1. `"e f g h i j \n k"`

### 2.4 Scenario 4: insertion at the end of the previous inserted into node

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

#### 2.4.1 Test 1

**Tree**:

![2.4.1 test initial tree](insert.ts-images/2.4.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl"` at offset 2.**

**Resulting tree**:

![2.4.1 test resulting final tree](insert.ts-images/2.4.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h _ _ _ _"`
2. `"i j \n k l _ _ _"`

#### 2.4.2 Test 2

**Tree**:

![2.4.2 test initial tree](insert.ts-images/2.4.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ef"` at offset 5.**

**Resulting tree**:

![2.4.2 test resulting final tree](insert.ts-images/2.4.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h i j \n k"`

### 2.5 Scenario 5: insertion at the start of the content

**Offset**: there does not exist a node such that the desired offset is `node's offset + length + 1`.  
**Buffer size**: the new content can fit inside the last buffer.  
**Buffer appendability**: the last buffer can be appended to.

Operations performed:

- **Create** a new node
- **Append** to the last buffer

#### 2.5.1 Test

**Tree**:

![2.5.1 test initial tree](insert.ts-images/2.5.1-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f _ _ _ _ _ _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"gh\nij"` at offset 0.**

**Resulting tree**:

![2.5.1 test resulting final tree](insert.ts-images/2.5.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f g h \n i j _"`

### 2.6 Scenario 6: insertion at the start of the content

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

#### 2.6.1 Test 1

**Tree**:

![2.6.1 test initial tree](insert.ts-images/2.6.1-tree.svg)

**Buffers**:

0.`"a b c \n d e f _"`

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"gh\nij"` at offset 0.**

**Resulting tree**:

![2.6.1 test resulting final tree](insert.ts-images/2.6.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f _"`
1. `"g h \n i j _ _ _"`

#### 2.6.2 Test 2

**Tree**

![2.6.2 test initial tree](insert.ts-images/2.6.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ef"` at offset 0.**

**Resulting tree**:

![2.6.2 test resulting final tree](insert.ts-images/2.6.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"e f _ _ _ _ _ _"`

#### 2.6.3 Test 3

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

![Inserting a node after the root leads to the node being placed on the left of the next node.](./insert.ts-images/2.6.3-next-is-left.svg)

**Inserting a node after the root leads to the node being placed on the right of the node to insert after.**

![Inserting a node after the root leads to the node being placed on the right of the node to insert after.](./insert.ts-images/2.6.3-next-is-right.svg)

The test is as follows:

Text is inserted between `"_"` and `"Quote"`, as seen below:

_Before_:

![Before inserting content](./insert.ts-images/2.6.3-before.jpg)

_After__:

![After inserting content](./insert.ts-images/2.6.3-after.jpg)

### 2.7 Scenario 7: insertion inside a node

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

#### 2.7.1 Test 1

**Tree**:

![2.7.1 test initial tree](insert.ts-images/2.7.1-tree.svg)

**Buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl"` at offset 5.**

**Resulting tree**:

![2.7.1 test resulting final tree](insert.ts-images/2.7.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f g h i j \n k l _ _"`

#### 2.7.2 Test 2

This test addresses a bug discovered during the testing of the markdown editor. The prior behaviour for inserting content into a node was to:

1. Split the nodes.
2. Replace the old node with the first new sub-node.
3. Insert the second new sub-node into the red-black tree.
4. Insert the new content into the red-black tree.

Sometimes, splitting a node would cause the `leftCharCount` and `leftLineFeedCount` of the parent nodes to be incorrect. This would typically occur when insertions had prior to the current insertion (the insertions were also prior to the current insertion location).

Original output:

![Screenshot of the original text](./insert.ts-images/2.7.2-original_text.jpg)

##### Insertion 1

Insert `"a"` into `line: 0, column: 1`.

![Screenshot of the text after the first insertion](./insert.ts-images/2.7.2-insertion1.jpg)

##### Insertion 2

Insert `"a"` into `line: 1, column: 1`.

![Screenshot of the text after the second insertion](./insert.ts-images/2.7.2-insertion2.jpg)

##### Insertion 3

Insert `"a"` into `line: 2, column: 1`.

![Screenshot of the text after the third insertion](./insert.ts-images/2.7.2-insertion3.jpg)

A typical failure looks like:

![Screenshot of a typical failure after the third insertion](./insert.ts-images/2.7.2-insertion3-failure.jpg)

### 2.8 Scenario 8: insertion inside a node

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

#### 2.8.1 Test 1

**Tree**:

![2.8.1 test initial tree](insert.ts-images/2.8.1-tree.svg)

**Buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`

**Max buffer length**: 16

`previouslyInsertedNodeIndex: 0`  
`previouslyInsertedNodeOffset: 0`

**Insert `"ij\nkl\nmn"` at offset 8.**

**Resulting tree**:

![2.8.1 test resulting final tree](insert.ts-images/2.8.1-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d e f g h _ _ _ _ _ _ _"`
1. `"i j \n k l \n m n _ _ _ _ _ _ _ _"`

#### 2.8.2 Test 2

**Tree**:

![2.8.2 test initial tree](insert.ts-images/2.8.2-tree.svg)

**Buffers**:

0. `"a b c \n d _ _ _"` _readonly_

**Max buffer length**: 8

`previouslyInsertedNodeIndex: null`  
`previouslyInsertedNodeOffset: null`

**Insert `"ef"` att offset 1.**

**Resulting tree**:

![2.8.2 test resulting final tree](insert.ts-images/2.8.2-final-tree.svg)

**Resulting buffers**:

0. `"a b c \n d _ _ _"` _readonly_
1. `"b c \n d _ _ _ _"`
