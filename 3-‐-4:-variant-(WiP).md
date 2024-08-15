Last time, we optimized our renders by moving from `useReducer` to a `zustand` store on our `step-3` branch. This time, we'll switch things up by adding a new feature.

# Multiple TODO States
In a traditional todo app, we just have checkboxes that represent the state of our items, but we don't _have_ to leave it there. Instead, we can provide finer-grained todo states.

Rather than having two states, todo (off) and done (on), we'll have four: todo, on hold, sleep (until a given date), and done. We _could_ represent this with a union of string literal types:
```typescript
type TodoState = "todo" | "onHold" | "sleep" | "done"
type TodoItem = {
  state: TodoState,
  sleepDate?: Date,
  ...
}
```
However, this has a problem: presumably, when we're in the `sleep` state, we'd like to make sure that `sleepDate` is not undefined, and when we're in another state, it doesn't mean anything, so we might as well drop it. This is _not_ reflected in the type we defined above, so Typescript can't help us validate those rules, which isn't great. 

Instead, we should really be using a discriminated union, like we did for our action type.
# Variant
If we're going to make more use of discriminated unions, let's pull a helper library for them: `variant`.
```
yarn add variant
```
`variant` gives us some convenience functions for both creating and using discriminated unions (also known as variants). Before we implement our new feature, let's try it out by updating our actions to make use of it.

## Definition
First, recall the current type:
```typescript
// src/todo/reducer.ts
export type TodoAction =
  | { type: "userAddedItem" }
  | { type: "userToggledItem"; index: number }
  | { type: "userEditedItemTitle"; index: number; title: string | undefined }
  | { type: "userRemovedItem"; index: number }
  | { type: "userAddedNote"; itemIndex: number; contents: string }
  | {
      type: "userEditedNote";
      itemIndex: number;
      noteIndex: number;
      contents: string;
    }
  | { type: "userRemovedNote"; itemIndex: number; noteIndex: number };
```

To swap this over to `variant`, we'll first need to define the _creators_ for our variant type. This starts with:
```typescript
// src/todo/reducer.ts
export const TodoAction = variantModule({
})
```
To add cases, we must add properties to the object in `variantModule`. The simplest case is an empty variant:
```typescript
// src/todo/reducer.ts
export const TodoAction = variantModule({
  userAddedItem: {},
})
```

For our other cases, we can use a helper function provided by variant: `fields`. We simply put the non-type properties into its type argument:
```typescript
// src/todo/reducer.ts
export const TodoAction = variantModule({
  userAddedItem: {},
  userToggledItem: fields<{ index: number }>(),
  userEditedItemTitle: fields<{ index: number; title: string | undefined }>(),
  userRemovedItem: fields<{ index: number }>(),
  userAddedNote: fields<{ itemIndex: number; contents: string }>(),
  userEditedNote: fields<{
    itemIndex: number;
    noteIndex: number;
    contents: string;
  }>(),
  userRemovedNote: fields<{ itemIndex: number; noteIndex: number }>(),
});
```
Now that we've defined its creators, we can use type helpers from variant to generate the type-level representation of a `TodoAction`. We commonly refer to this as variant's "wart", since it's ugly, but it is generally useful:
```diff
// src/todo/reducer.ts
-export type TodoAction =
- | { type: "userAddedItem" }
- | { type: "userToggledItem"; index: number }
- | { type: "userEditedItemTitle"; index: number; title: string | undefined }
- | { type: "userRemovedItem"; index: number }
- | { type: "userAddedNote"; itemIndex: number; contents: string }
- | {
-     type: "userEditedNote";
-     itemIndex: number;
-     noteIndex: number;
-     contents: string;
-   }
- | { type: "userRemovedNote"; itemIndex: number; noteIndex: number };
+export type TodoAction<T extends TypeNames<typeof TodoAction> = undefined> =
+ VariantOf<typeof TodoAction, T>;
```
After swapping this out, everything should still typecheck, since we've effectively replicated our original implementation. 
## Creation
Now that we've defined creators for our actions, we can use them to generate our variant values. It's worth noting that, because our existing code is fairly simple, TS could help us infer types pretty well; however, as variant creation gets further away from its usage, this inference breaks down. Using creators helps in this case, since it provides a function type for Typescript to latch onto.

We'll start in `src/todo/list.tsx`, in particular, the `dispatch` call:
```typescript
// src/todo/list.tsx
        onClick={() => dispatch({ type: "userAddedItem" })}
```

We'll replace the direct creation with a call to `TodoAction.userAddedItem`. Since this particular variant is defined with `{}`, we don't need to pass in an argument:
```typescript
// src/todo/list.tsx
-       onClick={() => dispatch({ type: "userAddedItem" })}
+       onClick={() => dispatch(TodoAction.userAddedItem())}
```

With that done, let's look at `src/todo/entry.tsx` next. When a variant is defined with `fields`, we need to pass in an object with the properties from its definition. For `entry.tsx`, this amounts to:
```typescript
// src/todo/entry.tsx
-         onClick={() => dispatch({ type: "userRemovedItem", index })}
+         onClick={() => dispatch(TodoAction.userRemovedItem({ index })}
...
-     onClick={() => dispatch({ type: "userToggledItem", index })}
+     onClick={() => dispatch(TodoAction.userToggledItem({ index })}
...
-     onChange={e =>
-       dispatch({
-         type: "userEditedItemTitle",
-         index,
-         title: e.target.value || undefined,
-       })
-     }
+     onChange={e =>
+       dispatch(
+         TodoAction.userEditedItemTitle({
+           index,
+           title: e.target.value || undefined,
+         })
+       )
```
Finally, we'll look at `src/todo/notes-dialog.tsx`. Nothing too different in this file:
```diff
// src/todo/notes-dialog.tsx
-                 dispatch({ type: "userRemovedNote", itemIndex, noteIndex });
+                 dispatch(TodoAction.userRemovedNote({itemIndex, noteIndex}));
-               dispatch(
-                 noteIndex !== undefined
-                   ? {
-                       type: "userEditedNote",
-                       itemIndex,
-                       noteIndex,
-                       contents: text,
-                     }
-                   : { type: "userAddedNote", itemIndex, contents: text }
-               );
+               dispatch(
+                 noteIndex !== undefined
+                   ? TodoAction.userEditedNote({
+                       itemIndex,
+                       noteIndex,
+                       contents: text,
+                     })
+                   : TodoAction.userAddedNote({
+                       itemIndex,
+                       contents: text,
+                     })
+               );
```
## Consumption
The final capability of `variant` is to make it easier to consume discriminated unions, i.e. see which one you have, and choose different behavior or values depending on it. The main way to do this is via the `match` helper, which we'll use in place of our switch inside of `todoReducer`.

First, we'll replace the outer body of the switch:
```diff
// src/todo/reducer.ts
-): TodoState => {
-  switch (action.type) {
+): TodoState =>
+  match(action, {
   /*
...
-   }
-};
   */
+  });
```
The block comment here serves two purposes:
1. Without it, we'd have invalid syntax, which results in a bunch of errors we plan to get rid of anyway.
2. With it, we can see one typescript error. It's not the easiest thing to read, but the error is basically just complaining that we're not handling all of the possible values of our action. We should see that go away once we've ported all the switch cases over.
Also, note that we pass match the _whole_ variant, not just the type. 

Now we want to swap each `case` of our `switch` statement with a function-valued property. We'll start with `userAddedItem`, as it has no additional values to handle.
```diff
// src/todo/reducer.ts
-   case "userAddedItem":
-     return [...state, emptyItem];
+   userAddedItem: () => [...state, emptyItem],
```
Each of our functions will receive their value as their only argument. As such, we can use object destructuring to grab data from our variant cases. For `userToggledItem`, this amounts to:
```diff
// src/todo/reducer.ts
-   case "userToggledItem":
-     return state.map((item, ind) =>
-       ind === action.index ? { ...item, isDone: !item.isDone } : item
-     );
+   userToggledItem: ({ index }) =>
+     state.map((item, ind) =>
+       ind === index ? { ...item, isDone: !item.isDone } : item
+     ),
```
We can do something similar for `userEditedItemTitle`, destructuring _two_ values off of our variant value:
```diff
// src/todo/reducer.ts
-   case "userEditedItemTitle":
-     return state.map((item, ind) =>
-       ind === action.index ? { ...item, title: action.title } : item
-     );
+   userEditedItemTitle: ({ index, title }) =>
+     state.map((item, ind) =>
+       ind === index ? { ...item, title: title } : item
+     ),
```
Rinse and repeat for our remaining actions:
```diff
// src/todo/reducer.ts
-   case "userRemovedItem":
-     return state.filter((_, ind) => ind !== action.index);
+   userRemovedItem: ({ index }) => state.filter((_, ind) => ind !== index),
-   case "userAddedNote":
-     return state.map((item, ind) =>
-       ind === action.itemIndex
-         ? { ...item, notes: [...item.notes, action.contents] }
-         : item
-     );
+   userAddedNote: ({ itemIndex, contents }) =>
+     state.map((item, ind) =>
+       ind === itemIndex ? { ...item, notes: [...item.notes, contents] } : item
+     ),
-   case "userEditedNote":
-     return state.map((item, ind) =>
-       ind === action.itemIndex
-         ? {
-             ...item,
-             notes: item.notes.map((note, ind) =>
-               action.noteIndex === ind ? action.contents : note
-             ),
-           }
-         : item
-     );
+   userEditedNote: ({ itemIndex, noteIndex, contents }) =>
+     state.map((item, ind) =>
+       ind === itemIndex
+         ? {
+             ...item,
+             notes: item.notes.map((note, ind) =>
+               noteIndex === ind ? contents : note
+             ),
+           }
+         : item
+     ),
-   case "userRemovedNote":
-     return state.map((item, ind) =>
-       ind === action.itemIndex
-         ? {
-             ...item,
-             notes: item.notes.filter((_, ind) => action.noteIndex !== ind),
-           }
-         : item
-     );
+   userRemovedNote: ({ itemIndex, noteIndex }) =>
+     state.map((item, ind) =>
+       ind === itemIndex
+         ? {
+             ...item,
+             notes: item.notes.filter((_, ind) => noteIndex !== ind),
+           }
+         : item
+     ),
```
And with that, we can remove the block comment, and typescript should be happy.