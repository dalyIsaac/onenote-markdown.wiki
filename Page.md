The contents for a page is stored in an object containing a piece table. The implementation of the piece table is based on:

- the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer)
- this [blog post](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation) from the Visual Studio Code team
- [Data Structures for Text Sequences by Charles Crowley](https://www.cs.unm.edu/~crowley/papers/sds.pdf)
- [Introduction to Algorithms Third Edition by CLRS](https://labs.xjtudlc.com/labs/wldmt/reading%20list/books/Algorithms%20and%20optimization/Introduction%20to%20Algorithms.pdf)

Each `PageContent` object contains:

- a list of buffers
- the newline format (e.g. CRLF or LF, as a list of the Unicode values)
- a list of nodes
- the index of the root node

Like the Visual Studio Code implementation, a red-black tree is used to store the nodes to improve inserting, deleting, and finding nodes - for the specifics read their [blog post](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation#_finding-a-new-text-buffer-implementation).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Differences from VSCode](#1-differences-from-vscode)
- [2. Offsets](#2-offsets)

# 1. Differences from VSCode

The [VSCode `TreeNode` class](https://github.com/Microsoft/vscode/blob/6dee339629574b60e9651f04e57374d9f564526d/src/vs/editor/common/model/pieceTreeTextBuffer/rbTreeBase.ts#L8) has a structure roughly like:

```TypeScript
{
    parent: TreeNode;
    left: TreeNode;
    right: TreeNode;
    color: NodeColor;

    // Piece
    piece: Piece;
    size_left: number; // size of the left subtree (not inorder)
    lf_left: number; // line feeds cnt in the left subtree (not in order)
}
```

The [VSCode `PieceTreeBase` class](https://github.com/Microsoft/vscode/blob/6dee339629574b60e9651f04e57374d9f564526d/src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeBase.ts#L269) has a structure roughly like:

```TypeScript
{
    root: TreeNode;
    _buffers: StringBuffer[];
    _lineCnt: number;
    _length: number;
    _EOL: string;
    _EOLLength: number;
    _EOLNormalized: boolean;
}
```

As seen above, a piece table (which is analogous to `PageContent`) only stores the `root: TreeNode` node. Navigating through the tree is thus done by using the `parent`, `left`, and `right` properties of the `TreeNode` class. However, having a deep structure object structure is not conducive for the chosen state container, [Redux](https://redux.js.org/), which relies on immutability. As stated in [Immutable Update Patterns](https://redux.js.org/recipes/structuring-reducers/immutable-update-patterns#immutable-update-patterns), "The key to updating nested data is **that _every_ level of nesting must be copied and updated appropriately.**".

In order to avoid having a "deep state", all the nodes are stored inside `nodes: Node[]` array, where each node has the **index** of the `parent`, `left`, and `right` nodes inside the `nodes: Node[]` array:

```TypeScript
export interface Node {
  ...
  parent: number;
  left: number;
  right: number;
  ...
}
```

It should be noted that modifying nodes can look messy, resulting in:

```TypeScript
page.nodes[page.nodes[page.nodes[x].parent].parent] = {
    ...page.nodes[page.nodes[page.nodes[x].parent].parent],
    color: Color.Red,
};
```

which is analogous to

```TypeScript
x.parent.parent.color = Color.Red;
```

On first glance, to make the code cleaner it would seem a good idea to do something along the vein of:

```TypeScript
const xNode = page.nodes[x];
const xParent = page.nodes[xNode.parent];
const xGrandParent = page.nodes[xParent.parent];

xGrandParent = {
    ...xGrandParent,
    color: Color.Red,
};
```

This can cause instances where object references aren't updated - for more see [issue #15](https://github.com/dalyIsaac/onenote-markdown/issues/15).

# 2. Offsets

Like the Visual Studio Code implementation, the offset (number) range `{ start: x, end: y }` refers to the range of characters starting from the position `x` to the character before the position `y`.
