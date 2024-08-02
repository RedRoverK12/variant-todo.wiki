# Setup
If you haven't already, pull down [our starting branch, `step-0`](https://github.com/RedRoverK12/variant-todo/tree/step-0). We'll also be using the [react developer tools](https://react.dev/learn/react-developer-tools) to visualize re-renders, so install those if you haven't already.

We've started with a basic `vite` React todo app.
* Before doing anything else, make sure to run `yarn` to install all dependencies.
* To print out any type errors (which shouldn't exist), run `yarn typecheck`; to watch for new ones as we make edits, `yarn typecheck -w`.
* To see the app in action, run `yarn dev`.

Personally, I recommend running `yarn typecheck -w` and `yarn dev` while working through these, to be able to see both the compile time and run time changes we make, but it's your call.

Once that's done, visiting the page given by `yarn dev` should show us nothing shocking:
![2024-08-01_14-35](https://github.com/user-attachments/assets/03232f07-f611-42f2-8163-afbbc7b32764)

# Performance
Let's explore how this page _performs_ by going into our react devtools, and having them show us rerenders:
![2024-08-01_14-39](https://github.com/user-attachments/assets/0cdd997b-edd2-42bf-8fec-65d323972cb2)
With that on and the tools open, when we make edits to the todo list, react puts up borders around rerendered components. 

If we add, edit, or remove any items, we see that the _entire list_ rerenders.
![2024-08-01 14-47-22](https://github.com/user-attachments/assets/3348fa40-3a4e-430a-aebf-c6bdf2159e6b)

This is _in spite of_ each row being wrapped in a `React.memo`. The problem is at the render site, inside of `src/todo/list.tsx`:
```typescript
// src/todo/list.tsx
<TodoEntry
  index={index}
  item={item}
  setItem={newItem =>
    setItems(items =>
      items.map((item, ind) => (ind === index ? newItem : item))
    )
  }
  deleteItem={() =>
    setItems(items => items.filter((_, ind) => index !== ind))
  }
/>
```
Note that `setItem` and `deleteItem` are defined in-place; this means that, whenever the overall _list_ rerenders, each item receives _new_ versions of these two properties. Worse, because the `index` of the item is used in the callbacks, we can't _just_ pull them into a `useMemo`. We need to be able to pass a consistent reference into these components.

# Defining a reducer
We _could_ pass `setItems` into these components, but this would tie `TodoEntry`'s API closely to the implementation of `TodoList`; unideal, especially since `TodoList` already depends on `TodoEntry`. Instead, we'll extract the state logic into a reducer, which can be used by both components.

We'll work in a new file, `src/todo/reducer.ts`. The type of a reducer is:
```typescript
type Reducer<S, A> = (prevState: S, action: A) => A
```
In other words, a reducer is a function, which takes in a state and an action, producing a new state. Additionally, this function should be _pure_. In other words, for given inputs, it should return identical outputs, and have no side effects.

To write our reducer then, we should first determine our state and action types. State is straightforward: we were storing a list of `TodoItem`s before, so we'll do it again. We'll also define an `initialTodoState`, so we only need to edit `reducer.ts` when we change it in the future.
```typescript
// src/todo/reducer.ts
import { TodoItem } from "./types";

export type TodoState = TodoItem[];
export const initialTodoState: TodoState = []
```

To determine our actions, we should think in terms of _individual interactions with our state_. In this case, these only happen through the UI: a user can
* Add an item
* Toggle an item's checkbox
* Edit an item's title
* Remove an item

These will be our actions. As is conventional for reducers, our actions will all be objects with a string `type` property, which also carry any additional data needed for the reducer to do its work. To define the type of one of these actions, we'll use union syntax:
```typescript
// src/todo/reducer.ts
export type TodoAction =
  | { type: "userAddedItem" }
  | { type: "userToggledItem", index: number }
  | { type: "userEditedItemTitle", index: number, title: string | undefined }
  | { type: "userRemovedItem", index: number }
```

Now we can write our reducer. We'll start with an empty function body, annotating input and output types:
```typescript
// src/todo/reducer.ts
export const todoReducer = (state: TodoState, action: TodoAction): TodoState => {
}
```

Now we need to actually satisfy that return type. Since each possible action has a unique `type`, we can `switch` on it:
```typescript
// src/todo/reducer.ts
export const todoReducer = (state: TodoState, action: TodoAction): TodoState => {
  switch (action.type) {
    case "userAddedItem":
    case "userToggledItem":
    case "userEditedItemTitle":
    case "userRemovedItem":
  }
}
```

Now, we can roughly copy the logic from `src/todo/list.tsx` to actually implement each action. Remember: a reducer is a _pure_ function, so we should _not_ mutate the incoming `state`, only derive new state.
```typescript
// src/todo/reducer.ts
export const todoReducer = (state: TodoState, action: TodoAction): TodoState => {
  switch (action.type) {
    case "userAddedItem":
      return [...state, emptyItem];
    case "userToggledItem":
      return state.map((item, ind) => ind === action.index ? {...item, isDone: !item.isDone} : item );
    case "userEditedItemTitle":
      return state.map((item, ind) => ind === action.index ? {...item, title: action.title} : item);
    case "userRemovedItem":
      return state.filter((_, ind) => ind !== action.index)
  }
}
```
# Using our reducer
Now we need to actually swap out our `useState` in `TodoList`; we'll let Typescript guide us to what we need to change after that.
```diff
// src/todo/list.tsx
-   const [items, setItems] = useState<TodoItem[]>([]);
+   const [items, dispatch] = useReducer(todoReducer, initialTodoState);
```

This causes type errors in the `Button` and `TodoList` renders. We'll start with `Button`: in order to update the state, we need to pass an action to `dispatch`. Autocomplete should help when typing it out.
```diff
// src/todo/list.tsx
-        onClick={() => setItems(items => [...items, emptyItem])}
+        onClick={() => dispatch({type: "userAddedItem"})}
```

With that done, we need to be a little more careful with `TodoEntry`. If we just redefine `setItem` and `deleteItem`, we won't prevent the rerenders. Instead, we should remove those props, and replace them with a `dispatch` prop.
```diff
// src/todo/entry.tsx
-  setItem: (item: TodoItem) => void;
-  deleteItem: () => void;
+  dispatch: Dispatch<TodoAction>
```

Now we'll need to swap their calls with dispatches:
```diff
// src/todo/entry.tsx
-          onChange={e => setItem({ ...item, isDone: e.target.checked })}
+          onChange={() => dispatch({ type: "userToggledItem", index })}
...
-          onChange={e =>
-            setItem({ ...item, title: e.target.value || undefined })
-          }
+          onChange={e =>
+            dispatch({
+              type: "userEditedItemTitle",
+              index,
+              title: e.target.value || undefined,
+            })
+          }
...
-        <IconButton onClick={deleteItem}>
+        <IconButton
+          onClick={() => dispatch({ type: "userRemovedItem", index })}
+        >
```

Finally, back in `list.tsx`, we can swap out those properties:
```diff
-            setItem={newItem =>
-              setItems(items =>
-                items.map((item, ind) => (ind === index ? newItem : item))
-              )
-            }
-            deleteItem={() =>
-              setItems(items => items.filter((_, ind) => index !== ind))
-            }
+            dispatch={dispatch} 
```
With that done, if we go back into profiling our app, we can see that our items are no longer rerendered when adding or editing other items:
![2024-08-01 18-01-54](https://github.com/user-attachments/assets/ecd7e8b7-92de-4432-a0b8-d1e8d7db4ede)

Deleting is less kind: it rerenders each item _below_ the deleted item.
![2024-08-01 18-04-09](https://github.com/user-attachments/assets/e1ab93a8-ebdf-431d-9290-63c1ecab0db4)

We'll handle that performance concern later; for now, we should now be in the same state as the `step-1` branch!