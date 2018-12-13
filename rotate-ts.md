As stated in [Introduction to Algorithms Third Edition by CLRS](https://mcdtu.files.wordpress.com/2017/03/introduction-to-algorithms-3rd-edition-sep-2010.pdf), `leftRotate` and `rightRotate` are used to modify the tree to ensure that the properties of a red-black tree are adhered to.

This module provides the `leftRotate` and `rightRotate` functions.

## Tests

Note: The tests contain the full metadata for the nodes. Node numbers are also contained within the `buffer` property, as the `buffers` array is not being used in these tests.

### Left rotate

#### One node case

![Left rotate - one node](rotate-ts-images/left-one-node.svg)
