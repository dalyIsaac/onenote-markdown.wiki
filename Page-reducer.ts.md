This module contains the reducer for the `StatePages` slice of the state.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Immutability](#1-immutability)
- [2. Tests](#2-tests)
  - [2.1 Action tests](#21-action-tests)
  - [2.1.1 Invalid action type](#211-invalid-action-type)
  - [2.1.2 Invalid page id](#212-invalid-page-id)
  - [2.2 Common tree operations](#22-common-tree-operations)
    - [2.2.1 Insertion](#221-insertion)
    - [2.2.2 Deletion](#222-deletion)
    - [2.2.3 Replacement](#223-replacement)
    - [2.2.4 Create new page](#224-create-new-page)
    - [2.2.5 Parse an HTML page](#225-parse-an-html-page)

# 1. Immutability

To ensure immutability, for each action type the page is extracted into a new object, with new `buffers` and `nodes` arrays. This means the child funtions only have to worry about not mutating the individual nodes and buffers.

The extracted page is cast to `PageContentMutable`, which has the definition of:

``` TypeScript
export interface PageContentMutable {
  buffers: Buffer[];
  readonly newlineFormat: ReadonlyArray<CharValues>;
  nodes: Node[];
  root: number;
  previouslyInsertedNodeIndex: number | null;
  previouslyInsertedNodeOffset: number | null;
}
```

Note the type of `buffers` and `nodes` - they're not `ReadonlyArray<type>`. However, both `Buffer` and `Node` are immutable:

``` TypeScript
export interface Buffer {
  readonly isReadOnly: boolean;
  readonly lineStarts: ReadonlyArray<number>;
  readonly content: string;
}

export interface Node {
  readonly bufferIndex: number;
  readonly start: BufferCursor;
  readonly end: BufferCursor;
  readonly leftCharCount: number;
  readonly leftLineFeedCount: number;
  readonly length: number;
  readonly lineFeedCount: number;
  readonly color: Color;
  readonly parent: number;
  readonly left: number;
  readonly right: number;
}

export interface BufferCursor {
  readonly column: number;
  readonly line: number;
}
```
# 2. Tests

## 2.1 Action tests

## 2.1.1 Invalid action type

This ensures that the returned state will be the same object (i.e. same values and references).

## 2.1.2 Invalid page id

If the `pageId` of the page inside the action is **not inside the state** and the **action type is not `STORE_RECEIVED_PAGE`**, then the returned state will be the same page object as the page object passed in.

## 2.2 Common tree operations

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

![Initial tree](reducer.ts-images/test-tree.svg)

Notes for the tests below:

- Nodes which are colored in have content deleted from them.
- The offsets are the offsets of the node within the content at that time. Offsets are not actually stored inside the piece table - they are calculated using `leftCharCount`, `leftLineFeedCount`, `length`, and `lineFeedCount`.
- The offsets shown in the second diagram after a deletion are the offsets of the retained characters inside the text content/page _before_ the deletion occurred.
- Deleted nodes have the color black - this was done to make it easier for testing.
- Sorry for mangling the poem.

### 2.2.1 Insertion

This test ensures that an insertion takes place (and also checks that the insertion was correct, though this is tested more thoroughly in [tree/insert.ts](insert.ts)).

It also checks that the object references for the state are different. Checks for object references inside the page take place inside [tree/insert.ts](insert.ts).

![Insertion test trees](reducer.ts-images/1-2-1.svg)

### 2.2.2 Deletion

This test ensures that a deletion takes place (and also checks that the deletion was correct, though this is tested more thoroughly in [tree/delete.ts](delete.ts)).

It also checks that the object references for the state are different. Checks for object references take place in [tree/delete.ts](delete.ts).

![Deletion test trees](reducer.ts-images/1-2-2.svg)

### 2.2.3 Replacement

This test ensures that a replacement takes place (and also checks that the replacement was correct). A replacement consists of a deletion between two offsets, and an insertion at the start offset.

![Replacement test trees](reducer.ts-images/1-2-3.svg)

### 2.2.4 Create new page

This test was stolen from `createNewPage.ts`, to ensure that the reducer works when storing a new page inside the content. Creating a new page is tested more throughly in [tree/createNewPage.ts](createNewPage.ts).

### 2.2.5 Parse an HTML page

This test ensures that a OneNote page can be parsed into a `PageContent` object.

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{130}" style="margin-top:0pt; margin-bottom:0pt">
      <span style="font-weight:bold">&quot;this is bold and in quotes&quot;</span>
    </p> 
  </body>
</html>
```
