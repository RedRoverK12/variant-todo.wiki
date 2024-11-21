Make sure you're on `step-4`!
# Prop drilling
Currently, we're doing a decent amount of prop drilling, primarily surrounding the `index` of an entry. While this really isn't too bad, it _is_ a bit cumbersome, and in a production app, we might be dragging along a lot more than a single number. Let's see how it goes if we use a React Context to mitigate this problem.

# Creating Context
We'll place the definition of our context inside of a new file:
```typescript
// src/todo/entry-index-context.ts
import * as React from "react";

const Context = React.createContext<number | undefined>(undefined);
```

Note that we're not _exporting_ the context as-is. We don't have a good numeric default for this context, so we're setting it to undefined. If we directly exported the context, we'd then have to deal with `undefined` all over the place.

When it comes to accessing the context value, we'll use a little bit of trickery. We'll export a hook which accesses the index directly. If the index is undefined, we'll throw an error; otherwise, we'll pass the value along. While this _does_ introduce a runtime error, it should be thrown as soon as possible, making it unlikely to impact an end user.

```typescript
// src/todo/entry-index-context.ts
...
export const useEntryIndex = () => {
  const index = React.useContext(Context);
  if (index === undefined)
    throw "useEntryIndex called outside of EntryIndexProvider";
  return index;
};
```

We'll also need to provide a way to set the value. We _could_ define a provider in this file, but that would break `react-refresh`. Instead, we'll tell a white lie while exporting the context under a different name:
```typescript
// src/todo/entry-index-context.ts
...
export const EntryIndexContext = Context as Pick<
  React.Context<number>,
  "Provider"
>;
```

The `as` here prevents consumers from accidentally using `useContext` to get an unchecked value, while still allowing us to access the Provider, albeit with a more restricted type.

# Providing our context value:
First, we head to `src/todo/list.tsx`, and wrap our entries inside of our new provider.
```diff
// src/todo/list.tsx
-import { Fragment } from "react";
...
      {indices.map(index => (
-       <Fragment key={index}>
-         <TodoEntry index={index} />
-         <Divider />
-       </Fragment>
+       <EntryIndexContext.Provider key={index} value={index}>
+         <TodoEntry />
+         <Divider />
+       </Fragment>
      ))}
```

# Consuming our context value
Now we'll head over to `src/todo/entry.tsx` and start using it. First, `TodoEntry` itself:
```diff
// src/todo/entry.tsx
import { DatePicker } from "@mui/x-date-pickers";
+import { useEntryIndex } from "./entry-index-context";

-export const TodoEntry: React.FC<{
- index: number;
-}> = memo(({ index }) => {
+export const TodoEntry: React.FC = memo(() => {
  const dispatch = useTodoDispatch();
+ const index = useEntryIndex();
  return (
    <Grid container alignItems="center" item width="100%">
      <Grid item>
-       <Status index={index} />
+       <Status />
      </Grid>
      <Grid item>
-       <SleepUntil index={index} />
+       <SleepUntil />
      </Grid>
      <Grid item flex={1}>
-       <Title index={index} />
+       <Title />
      </Grid>
      <Grid item>
-       <ViewNotes index={index} />
+       <ViewNotes />
        <IconButton
          onClick={() => dispatch(TodoAction.userRemovedItem({ index }))}
        >
          <Delete />
        </IconButton>
      </Grid>
    </Grid>
  );
});
```

Now `Status`:
```diff
// src/todo/entry.tsx
-const Status: React.FC<{ index: number }> = ({ index }) => {
+const Status: React.FC = () => {
+ const index = useEntryIndex();
  const status = useTodoState(s => s[index].status.type);
  ...
};
```
`SleepUntil`:
```diff
// src/todo/entry.tsx
-const SleepUntil: React.FC<{ index: number }> = ({ index }) => {
+const SleepUntil: React.FC = () => {
+ const index = useEntryIndex();
  const untilDate = useTodoState(s =>
  ...
};
```
`Title`:
```diff
// src/todo/entry.tsx
-const Title: React.FC<{ index: number }> = ({ index }) => {
+const Title: React.FC = () => {
+ const index = useEntryIndex();
  const title = useTodoState(s => s[index].title ?? "");
  ...
};
```
and `ViewNotes`:
```diff
// src/todo/entry.tsx
-const ViewNotes: React.FC<{ index: number }> = ({ index }) => {
+const ViewNotes: React.FC = () => {
  const [dialogIsOpen, setDialogIsOpen] = useState(false);
  return (
    <>
      <IconButton onClick={() => setDialogIsOpen(true)}>
        <Note />
      </IconButton>
      <NotesDialog
        isOpen={dialogIsOpen}
-       itemIndex={index}
        onClose={() => setDialogIsOpen(false)}
      />
    </>
  );
};
```
Now we need to update the components within `src/todo/notes-dialog.tsx`. First `NotesDialog`:
```diff
import { TodoAction } from "./reducer";
+import { useEntryIndex } from "./entry-index-context";

// src/todo/entry.tsx
export const NotesDialog: React.FC<{
  isOpen: boolean;
- itemIndex: number;
  onClose: () => void;
-}> = ({ isOpen, itemIndex, onClose }) => {
+}> = ({ isOpen, onClose }) => {
  const [noteIndex, setNoteIndex] = useState<number>();
  const [showNewNote, setShowNewNote] = useState(false);
  return (
    <Dialog open={isOpen} onClose={onClose} fullWidth>
      {noteIndex !== undefined ? (
        <ShowNote
-         itemIndex={itemIndex}
          noteIndex={noteIndex}
          goBack={() => setNoteIndex(undefined)}
        />
      ) : showNewNote ? (
-       <ShowNote itemIndex={itemIndex} goBack={() => setShowNewNote(false)} />
+       <ShowNote goBack={() => setShowNewNote(false)} />
      ) : (
        <PickNote
-         itemIndex={itemIndex}
          goToShowNote={ind => setNoteIndex(ind)}
          goToNewNote={() => setShowNewNote(true)}
        />
      )}
    </Dialog>
  );
};
```
then `PickNote`:
```diff
const PickNote: React.FC<{
- itemIndex: number;
  goToShowNote: (index: number) => void;
  goToNewNote: () => void;
-}> = ({ itemIndex, goToShowNote, goToNewNote }) => {
+}> = ({ goToShowNote, goToNewNote }) => {
+ const itemIndex = useEntryIndex();
  const title = useTodoState(
  ...
};
```
and finally `ShowNote`:
```
const ShowNote: React.FC<{
- itemIndex: number;
  noteIndex?: number;
  goBack: () => void;
-}> = ({ itemIndex, noteIndex, goBack }) => {
+}> = ({ noteIndex, goBack }) => {
+ const itemIndex = useEntryIndex();
  const title = useTodoState(s => {
  ...
};
```

With that, we've successfully removed the need to thread the item index through the item's component tree, and should be up-to-date with the `step-5` branch! Next time, we'll return to optimization.