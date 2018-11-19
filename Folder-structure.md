In general, the folder structure inside `src` should be as follows:

```
/src
    /<componentName>
        model.ts
        actions.ts
        actions.test.ts
        <componentName>.ts
        <componentName>.test.ts
        <containerName>.ts
        <containerName>.test.ts
        reducer.ts
        reducer.test.ts
        <fileName>.ts
        <fileName>.test.ts

    reducer.ts
    reducer.test.ts
    index.tsx
    index.test.ts
    index.css
    App.tsx
    App.test.ts
    App.css
    ...
```

Items can be moved out of files if there is a large contingent of items relating to a similiar idea. For example, the `INode` interface and the associated `get` and `update` functions were moved into their own `node.ts` file from the `model.ts` file.
