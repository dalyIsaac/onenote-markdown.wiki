The contents for a page is stored in an object containing a piece table. The implementation of the piece table is based on:

- the [Visual Studio Code source code](https://github.com/Microsoft/vscode/tree/master/src/vs/editor/common/model/pieceTreeTextBuffer)
- this [blog post](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation) from the Visual Studio Code team
- [Data Structures for Text Sequences by Charles Crowley](https://www.cs.unm.edu/~crowley/papers/sds.pdf)
- [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/2017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf)

Each object contains:

- a list of buffers
- the newline format (e.g. CRLF or LF, as a list of the Unicode values)
- a list of nodes
- the index of the root node

Like the vscode implementation, a red-black tree is used to store the nodes to improve inserting, deleting, and finding nodes - for the specifics read their [blog post](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation#_finding-a-new-text-buffer-implementation).
