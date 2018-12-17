```JavaScript
{
    pages: StatePages, // contains the contents of a page, stored inside a piece table.
}
```

# Mutability

Objects stored inside the state are interfaces with only `readonly` properties. Constructing new objects inside reducers is done with an exact copy of the interfaces stored inside the state, but with the properties being editable. While placing the object inside the store, the object is cast to the immutable interface.

For example:

``` TypeScript
interface Position {
    readonly x: number;
    readonly y: number;
}

interface PositionMutable {
    x: number;
    y: number;
}

const q: PositionMutable = { x: 1, y: 2 };
newState = q as Position;
```

The advantage of this approach is that it doesn't create any overhead, due to the TypeScript compiler. The above code is compiled to:

``` JavaScript
var q = { x: 1, y: 2 };
newState = q;
```

However, there is a disadvantage in that interface definitions have a large amount of duplication. 
