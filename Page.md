The contents for a page is stored in an object containing a piece table. The implementation of the piece table is based on the source code and this [blog post](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation) from the Visual Studio Code team.

Each object contains:

- a list of buffers
- the newline format (e.g. CRLF or LF, as a list of the Unicode values)
- a list of nodes
- the index of the root node

Like the vscode implementation, a red-black tree is used to store the nodes. However, each node stores the _index_ of each node in the `nodes` property of each `IPagePieceTable`.
