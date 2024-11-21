Make sure you're on `step-4`!
# Context problems
Last time, we used selectors to prevent the `TodoList` component from rendering unnecessarily. We _could_ also use selectors for our individual items, but there's a problem: remember that a selector remembers _the last_ result it saw. If we use one selector for all of our items, the memoization will never come into play unless the list is only one item long; not very helpful.

We'd be better off if we could construct a new set of selectors for each item in our list. We could do this via hooks:
```typescript
export const useSelectItem = (index: number) => useMemo(() => ({
  selectA: createSelector(selectRoot, root => root[index]...),
  selectB: createSelector(selectRoot, root => root[index]...),
}),[index])
```
The problem here is, hooks aren't magically linked together. Calling `useSelectItem` in two different places will result in multiple instances of our selectors being created, resulting in needless garbage to collect and fewer memoized computations.

We could fix that issue by putting the selectors in context instead:
```typescript
type ItemSelectors = {
  selectA: (state: TodoState) => A;
  selectB: (state: TodoState) => B;
  ...
}
const ItemContext = createContext<ItemSelectors | undefined>(undefined);
export const useItemSelectors = () => useContext(ItemContext);
export const ItemProvider: React.FC<{index: number, children: React.ReactNode}> = ({children, index}) => {
  const selectors = useMemo(() => ({
    selectA: createSelector(selectRoot, root => root[index]...),
    selectB: createSelector(selectRoot, root => root[index]...),
    ...
  }),[index])
  return <ItemContext.Provider value={selectors}>{children}</ItemContext.Provider>
}
```
However, this would come with a major disadvantage: for each set of selectors we define, we need to create a new context. If nothing else, that would be cumbersome.

# Adding Bunshi
The [bunshi](https://www.bunshi.org/) library provides an alternative solution to this conundrum. Let's install it:
```
yarn add bunshi
```
Much like React context, `bunshi`'s scoped state works through provider components. _Unlike_ context, we can use that state inside of memoized blocks known as `molecules`.

To see what I mean, let's create a new file: `src/todo/scopes.ts`:
```typescript
// src/todo/scopes.ts
import { createScope, molecule, use } from "bunshi";
```

We'll create a scope: this is a container for a value, similar to a react context, which can be overridden for parts of the react component tree.
```typescript
// src/todo/scopes.ts
export const maybeItemIndexScope = createScope<number | undefined>(undefined);
```

Now, we'll create a molecule. The `molecule` function takes a callback; within the callback, we can call the `use` function to get the value of a scope, or another molecule, registering it as a dependency. In this case, we use it to remove the undefined case by throwing an error; this should catch a misuse of the molecule close to the start of our application.
```typescript
// src/todo/scopes.ts
export const itemIndexMolecule = molecule(() => {
  const maybeIndex = use(maybeIndexScope);
  if (maybeIndex === undefined)
    throw "indexMolecule used outside of provider";
  return maybeIndex;
});
```

Let's use that to create a couple of selectors, too:
```typescript
// src/todo/scopes.ts
export const sharedItemSelectorsMolecule = molecule(() => {
  const index = use(itemIndexMolecule);
  const selectItem = createSelector(selectRoot, root => root[index]);
  return {
    item: selectItem,
    title: createSelector(selectItem, item => item.title),
  };
});
```

While we're here, we can also add a scope for our note index:
```typescript
// src/todo/scopes.ts
export const maybeNoteIndexScope = createScope<number | undefined>();
```

Molecules can rely on more than one scope, so we can use both our scopes to make a note selector:
```
// src/
```

We _could_ add all of our selectors here, but an advantage of using bunshi is that we don't _have_ to, so we'll show that off in a moment.
# Providing our scope