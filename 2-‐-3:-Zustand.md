Before we start, make sure you have `step-2` (or your homegrown equivalent) ready to hand!

# Back to Rerenders
Let's look back to the React Profiler. You'll probably notice a few things, but here, we'll turn our eye to something that happens when adding a note:
![2024-08-05 14-08-03](https://github.com/user-attachments/assets/5d35b9ae-0192-40ca-a198-fc791ebc2d45)

Note how `Item 1`, the item I'm adding a note to, _fully_ rerenders, while the other two items do not. This is because we're threading the item state _through_ that component into the dialog. To mitigate this, we _could_ split the item components up further, but we'd _still_ end up rendering intermediate components, even if we don't touch other DOM nodes. Let's supplement that with another approach.

# Zustand
Let's pull in a library: [zustand](https://github.com/pmndrs/zustand).
```
yarn add zustand
```

Zustand (along with other libraries, such as [redux](https://redux.js.org/)) allows us to create _stores_ for our state. A store is a constant object, thus not causing rerenders when its state changes, but which can tell react that a given _part_ of the state has changed. This means, as long as a component has access to the store, whether through a singleton, context, or other means, we don't need to prop-drill any information stored in the state. So long as the component knows where to look, it can pull it out of the store directly.

Let's try adding it, and see how our renders look afterwards.

# Creating a store
First, let's create a new file at `src/store.ts`
```typescript
import { create } from "zustand";
import { devtools, redux } from "zustand/middleware";
import {
  initialTodoState,
  TodoAction,
  todoReducer,
  TodoState,
} from "./todo/reducer";
import { useCallback } from "react";

const wrappedReducer = (
  { state }: { state: TodoState },
  action: TodoAction
) => ({
  state: todoReducer(state, action),
});

const useStore = create(
  devtools(redux(wrappedReducer, { state: initialTodoState }))
);

export const useTodoState = <Result>(selector: (state: TodoState) => Result) =>
  useStore(useCallback(({ state }) => selector(state), [selector]));

const selectDispatch = ({
  dispatch,
}: {
  dispatch: (a: TodoAction) => TodoAction;
}) => dispatch;
export const useTodoDispatch = () => useStore(selectDispatch);
```

Here's a few notes:
* `create` will create a React hook interface to a new store. It's also possible to create a `store` without the hook, for more specialized use cases, but we don't need that here.
* The `redux` middleware allows us to use a reducer for our store state. `zustand` will insert the `dispatch` function as a property; to avoid any risk of our state being clobbered by that, we can just put it behind a `state` property. We then wrap `useStore` in other hooks so we don't have to drill down for state or dispatch.
* The `devtools` middleware integrates our store with [redux devtools](https://github.com/reduxjs/redux-devtools), for local monitoring and debugging.

# Using the store
We'll work top-down, starting at `src/todo/list.tsx`.

## TodoList
In `TodoList`, note that we only use the _indices_ of the list within the component itself; the _items_ of the list are being prop-drilled. The individual entries can select that themselves, thanks to `useTodoState`, so we only really need the indices here:

```diff
// src/todo/list.tsx
- const [items, dispatch] = useReducer(todoReducer, initialTodoState);
+ const indices = useTodoState(state => state.map((_, i) => i))
+ const dispatch = useTodoDispatch()
...
-     {items.map((item, index) => (
-       <Fragment key={index}>
-         <TodoEntry index={index} item={item} dispatch={dispatch} />
-         <Divider />
-       </Fragment>
-     ))}
+     {indices.map(index => (
+       <Fragment key={index}>
+         <TodoEntry index={index} />
+         <Divider />
+       </Fragment>
+     ))}
```
## TodoEntry
As previously mentioned, we can elide the `item` and `dispatch` props of `TodoEntry`, thanks to our store hooks:
```diff
// src/todo/entry.tsx
- item: TodoItem;
- dispatch: Dispatch<TodoAction>;
```
We _could_ now swap `item` out directly, but remember that, previously, the whole _row_ of our item would rerender when any _part_ of our item changed. We can fix that by splitting our component up further.

Let's start with the checkbox. We'll snip it out of the main component:
```diff
// src/todo/entry.tsx
-         <Checkbox
-           checked={item.isDone}
-           onChange={() => dispatch({ type: "userToggledItem", index })}
-         />
+         <IsDone index={index} />
```

We could extract our new component into its own file, but it's _pretty specific_ to our `TodoEntry`. Especially in a large codebase, every exported member of a file is another thing to pick through when using autocomplete. By having a balance of exported and local components, we can keep our JSX relatively terse, while not making everyone sift through a hundred different similarly-named components.

All that to say, we'll put our new `IsDone` component at the bottom of `todo/entry`. :wink:
```typescript
// src/todo/entry.tsx
const IsDone: React.FC<{ index: number }> = ({ index }) => {
  return (
    <Checkbox
      checked={item.isDone}
      onChange={() => dispatch({ type: "userToggledItem", index })}
    />
  );
};
```
Now, we need to actually pull the data out of our hooks:
```diff
// src/todo/entry.tsx
const IsDone: React.FC<{ index: number }> = ({ index }) => {
+ const isDone = useTodoState(s => s[index].isDone);
+ const dispatch = useTodoDispatch();
  return (
    <Checkbox
-     checked={item.isDone}
+     checked={isDone}
      onChange={() => dispatch({ type: "userToggledItem", index })}
    />
  );
};
```

We can do a similar thing for the title input. First snip it out:
```diff
// src/todo/entry.tsx
-         <TextField
-           fullWidth
-           size="small"
-           variant="outlined"
-           placeholder={`Item ${index + 1}`}
-           value={item.title ?? ""}
-           onChange={e =>
-             dispatch({
-               type: "userEditedItemTitle",
-               index,
-               title: e.target.value || undefined,
-             })
-           }
-         />
+         <Title index={index} />
```
then put it at the bottom:
```typescript
// src/todo/entry.tsx
const Title: React.FC<{ index: number }> = ({ index }) => {
  const title = useTodoState(s => s[index].title ?? "");
  const dispatch = useTodoDispatch();
  return (
    <TextField
      fullWidth
      size="small"
      variant="outlined"
      placeholder={`Item ${index + 1}`}
      value={title}
      onChange={e =>
        dispatch({
          type: "userEditedItemTitle",
          index,
          title: e.target.value || undefined,
        })
      }
    />
  );
};
```

Finally, we can do the same for the `Note` button and dialog, though we need to snip a little more, since we're storing that state locally.
```diff
// src/todo/entry.tsx
- const [dialogIsOpen, setDialogIsOpen] = useState(false);
...
  return (
-   <>
...
-         <IconButton onClick={() => setDialogIsOpen(true)}>
-           <Note />
-         </IconButton>
+         <ViewNotes index={index} />
...
-     <NotesDialog
-       isOpen={dialogIsOpen}
-       itemTitle={item.title ?? `Item ${index + 1}`}
-       itemIndex={index}
-       notes={item.notes}
-       onClose={() => setDialogIsOpen(false)}
-       dispatch={dispatch}
-     />
-   </>
```
And reconstitute below, trimming out the props that we'll use hooks for in the dialog itself:
```typescript
// src/todo/entry.tsx
const ViewNotes: React.FC<{ index: number }> = ({ index }) => {
  const [dialogIsOpen, setDialogIsOpen] = useState(false);
  return (
    <>
      <IconButton onClick={() => setDialogIsOpen(true)}>
        <Note />
      </IconButton>
      <NotesDialog
        isOpen={dialogIsOpen}
        itemIndex={index}
        onClose={() => setDialogIsOpen(false)}
      />
    </>
  );
};
```
Finally, we can remove the now-unused `item` in the exported component:
```diff
// src/todo/entry.tsx
}> = memo(({ index }) => {
- const item = useTodoState(s => s[index]);
  const dispatch = useTodoDispatch();
```
We'll see the fruits of our labor once we fix up `NotesDialog`.
## NotesDialog
First step: trim out the prop drilling for the main `NotesDialog`:
```diff
// src/todo/notes-dialog.tsx
export const NotesDialog: React.FC<{
  isOpen: boolean;
- itemTitle: string;
  itemIndex: number;
- notes: string[];
  onClose: () => void;
- dispatch: Dispatch<TodoAction>;
- }> = ({ isOpen, itemTitle, itemIndex, notes, onClose, dispatch }) => {
+ }> = ({ isOpen, itemIndex, onClose }) => {
  const [noteIndex, setNoteIndex] = useState<number>();
  const [showNewNote, setShowNewNote] = useState(false);
  return (
    <Dialog open={isOpen} onClose={onClose} fullWidth>
      {noteIndex !== undefined ? (
        <ShowNote
-         itemTitle={itemTitle}
          itemIndex={itemIndex}
-         existingNote={notes[noteIndex]}
          noteIndex={noteIndex}
          goBack={() => setNoteIndex(undefined)}
-         dispatch={dispatch}
        />
      ) : showNewNote ? (
        <ShowNote
-         itemTitle={itemTitle}
          itemIndex={itemIndex}
          goBack={() => setShowNewNote(false)}
-         dispatch={dispatch}
        />
      ) : (
        <PickNote
-         itemTitle={itemTitle}
+         itemIndex={itemIndex}
-         notes={notes}
          goToShowNote={ind => setNoteIndex(ind)}
          goToNewNote={() => setShowNewNote(true)}
        />
      )}
    </Dialog>
  );
};
```
And we'll work downwards from there. `PickNote`:
```diff
// src/todo/notes-dialog.tsx
const PickNote: React.FC<{
- itemTitle: string;
- notes: string[];
+ itemIndex: number;
  goToShowNote: (index: number) => void;
  goToNewNote: () => void;
-}> = ({ itemTitle, notes, goToShowNote, goToNewNote }) => (
+}> = ({ goToShowNote, goToNewNote }) => {
+ const title = useTodoState(
+   s => `Notes for ${s[itemIndex].title ?? `Item ${itemIndex + 1}`}`
+ );
+ const notes = useTodoState(s => s[itemIndex].notes);
- <>
+ return (<>
-   <DialogTitle>{`Notes for ${itemTitle}`}</DialogTitle>
+   <DialogTitle>{title}</DialogTitle>
    <DialogContent>
      ...
    </DialogContent>
  </>
-);
+)};
```
and `ShowNote`:
```diff
// src/todo/notes-dialog.tsx
const ShowNote: React.FC<{
- itemTitle: string;
  itemIndex: number;
- existingNote?: string;
  noteIndex?: number;
  goBack: () => void;
- dispatch: Dispatch<TodoAction>;
-}> = ({ itemTitle, itemIndex, existingNote, noteIndex, goBack, dispatch }) => {
+}> = ({ itemIndex, noteIndex, goBack }) => {
+ const title = useTodoState(s => {
+   const itemTitle = s[itemIndex].title ?? `Item ${itemIndex + 1}`;
+   return noteIndex === undefined
+     ? `New Note for ${itemTitle}`
+     : `Note ${noteIndex + 1} for ${itemTitle}`;
+ });
+ const existingNote = useTodoState(s =>
+   noteIndex !== undefined ? s[itemIndex].notes[noteIndex] : undefined
+ );
+ const dispatch = useTodoDispatch();
  const [text, setText] = useState(existingNote ?? "");
  return (
    <>
-     <DialogTitle>
-       {noteIndex !== undefined
-         ? `Note ${noteIndex + 1} for ${itemTitle}`
-         : `New note for ${itemTitle}`}
-     </DialogTitle>
+     <DialogTitle>{title}</DialogTitle>
      <DialogContent>
        ...
      </DialogContent>
      <DialogActions>
        ...
      </DialogActions>
    </>
  );
};
```
# Results
Well, that was a decent chunk of typing! Let's look at where it got us.

![2024-08-05 17-04-00](https://github.com/user-attachments/assets/0205d9b2-1aa6-4060-9803-dfd9d47b0a6e)

As hoped, when editing the checkbox, title, or notes of an item the rest of the item does _not_ render, unlike before. Note that we _didn't_ need to use `React.memo` on any of our components: we just removed the higher-level components' dependency on the minutia of the item's state. 

You _might_ have noticed that the _overall list_ still renders with every change; we'll fix that soon, but we have another topic to cover before then: variants!

For now, we should be synced up to the `step-3` branch!