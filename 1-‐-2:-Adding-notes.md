If you haven't already, make sure to check out the [step-1 branch](https://github.com/RedRoverK12/variant-todo/tree/step-1) or use your work from the previous step before starting.

Now that we've re-written our todo app into a reducer, let's add a new feature: each todo item will now have a list of notes associated with it, which can be viewed and edited in a dialog.

# Types
First we'll update the `TodoItem` type in `src/todo/types.ts`
```diff
export type TodoItem = {
  isDone: boolean;
  title: string | undefined;
+ notes: string[];
};
```
This will cause a single error in the definition below, since that's the only place we construct a `TodoItem`:
```diff
export const emptyItem: TodoItem = {
  isDone: false,
  title: undefined,
+ notes: [],
};
```
This should put us in a valid type state.

# Reducer
Now, in `src/todo/reducer.ts`, we'll add members of `TodoAction` to add, edit, and delete these notes:
```diff
export type TodoAction =
  | { type: "userAddedItem" }
  | { type: "userToggledItem"; index: number }
  | { type: "userEditedItemTitle"; index: number; title: string | undefined }
- | { type: "userRemovedItem"; index: number };
+ | { type: "userRemovedItem"; index: number }
+ | { type: "userAddedNote"; itemIndex: number; contents: string }
+ | {
+     type: "userEditedNote";
+     itemIndex: number;
+     noteIndex: number;
+     contents: string;
+   }
+ | { type: "userRemovedNote"; itemIndex: number; noteIndex: number };
```

This will cause a typescript error in `todoReducer` below, since we're now not handling our new actions, so we'll have to fix that, using array helpers to do the work.
```diff
export const todoReducer = (
  state: TodoState,
  action: TodoAction
): TodoState => {
  switch (action.type) {
    ...
    case "userRemovedItem":
      return state.filter((_, ind) => ind !== action.index);
+   case "userAddedNote":
+     return state.map((item, ind) =>
+       ind === action.itemIndex
+         ? { ...item, notes: [...item.notes, action.contents] }
+         : item
+     );
+   case "userEditedNote":
+     return state.map((item, ind) =>
+       ind === action.itemIndex
+         ? {
+             ...item,
+             notes: item.notes.map((note, ind) =>
+               action.noteIndex === ind ? action.contents : note
+             ),
+           }
+         : item
+     );
+   case "userRemovedNote":
+     return state.map((item, ind) =>
+       ind === action.itemIndex
+         ? {
+             ...item,
+             notes: item.notes.filter((_, ind) => action.noteIndex !== ind),
+           }
+         : item
+     );
  }
};
```

# UI
Now that our reducer is set up to handle notes, we can actually display them. I won't put you through the minutiae of making the dialog; just add a file to `src/todo/notes-dialog.tsx` with the following contents, though read through it if you like:
```typescript
import {
  Button,
  Dialog,
  DialogActions,
  DialogContent,
  DialogTitle,
  Grid,
  TextField,
  Typography,
} from "@mui/material";
import { Dispatch, useState } from "react";
import { TodoAction } from "./reducer";

export const NotesDialog: React.FC<{
  isOpen: boolean;
  itemTitle: string;
  itemIndex: number;
  notes: string[];
  onClose: () => void;
  dispatch: Dispatch<TodoAction>;
}> = ({ isOpen, itemTitle, itemIndex, notes, onClose, dispatch }) => {
  const [noteIndex, setNoteIndex] = useState<number>();
  const [showNewNote, setShowNewNote] = useState(false);
  return (
    <Dialog open={isOpen} onClose={onClose} fullWidth>
      {noteIndex !== undefined ? (
        <ShowNote
          itemTitle={itemTitle}
          itemIndex={itemIndex}
          existingNote={notes[noteIndex]}
          noteIndex={noteIndex}
          goBack={() => setNoteIndex(undefined)}
          dispatch={dispatch}
        />
      ) : showNewNote ? (
        <ShowNote
          itemTitle={itemTitle}
          itemIndex={itemIndex}
          goBack={() => setShowNewNote(false)}
          dispatch={dispatch}
        />
      ) : (
        <PickNote
          itemTitle={itemTitle}
          notes={notes}
          goToShowNote={ind => setNoteIndex(ind)}
          goToNewNote={() => setShowNewNote(true)}
        />
      )}
    </Dialog>
  );
};

const PickNote: React.FC<{
  itemTitle: string;
  notes: string[];
  goToShowNote: (index: number) => void;
  goToNewNote: () => void;
}> = ({ itemTitle, notes, goToShowNote, goToNewNote }) => (
  <>
    <DialogTitle>{`Notes for ${itemTitle}`}</DialogTitle>
    <DialogContent>
      <Grid container flexDirection="column" gap={2}>
        {notes.map((note, index) => (
          <Grid
            container
            item
            flexDirection="row"
            alignItems="center"
            key={index}
            wrap="nowrap"
          >
            <Grid item flex={1} minWidth={0}>
              <Typography
                textOverflow="ellipsis"
                whiteSpace="nowrap"
                overflow="hidden"
              >
                {note}
              </Typography>
            </Grid>
            <Grid item>
              <Button onClick={() => goToShowNote(index)}>Edit</Button>
            </Grid>
          </Grid>
        ))}
        <Button variant="contained" onClick={() => goToNewNote()}>
          Add Note
        </Button>
      </Grid>
    </DialogContent>
  </>
);

const ShowNote: React.FC<{
  itemTitle: string;
  itemIndex: number;
  existingNote?: string;
  noteIndex?: number;
  goBack: () => void;
  dispatch: Dispatch<TodoAction>;
}> = ({ itemTitle, itemIndex, existingNote, noteIndex, goBack, dispatch }) => {
  const [text, setText] = useState(existingNote ?? "");
  return (
    <>
      <DialogTitle>
        {noteIndex !== undefined
          ? `Note ${noteIndex + 1} for ${itemTitle}`
          : `New note for ${itemTitle}`}
      </DialogTitle>
      <DialogContent>
        <TextField
          fullWidth
          multiline
          value={text}
          onChange={e => setText(e.target.value)}
        />
      </DialogContent>
      <DialogActions>
        <Grid
          container
          flexDirection="row"
          justifyContent="space-between"
          width="100%"
          wrap="nowrap"
          flex={1}
        >
          <Grid item>
            {noteIndex !== undefined && (
              <Button
                onClick={() => {
                  dispatch({ type: "userRemovedNote", itemIndex, noteIndex });
                  goBack();
                }}
              >
                Delete
              </Button>
            )}
          </Grid>
          <Grid item>
            <Button
              onClick={() => {
                goBack();
              }}
            >
              {existingNote ? "Discard Changes" : "Discard"}
            </Button>
            <Button
              variant="contained"
              onClick={() => {
                dispatch(
                  noteIndex !== undefined
                    ? {
                        type: "userEditedNote",
                        itemIndex,
                        noteIndex,
                        contents: text,
                      }
                    : { type: "userAddedNote", itemIndex, contents: text }
                );
                goBack();
              }}
            >
              Save
            </Button>
          </Grid>
        </Grid>
      </DialogActions>
    </>
  );
};
```
 
Now, we just need to update our `TodoEntry` in `src/todo/entry.tsx`. First, we'll add a `useState` for the dialog:
```diff
}> = memo(({ index, item, dispatch }) => {
+ const [dialogIsOpen, setDialogIsOpen] = useState(false);
  return (
```
Now we need to _render_ the dialog, so we'll add a fragment around our outermost `Grid`:
```diff
  return (
+    <>
      <Grid container alignItems="center" item width="100%">
...
      </Grid>
    </>
  );
```
And now at the end of the JSX, we'll actually render the thing:
```diff
      </Grid>
+     <NotesDialog
+       isOpen={dialogIsOpen}
+       itemTitle={item.title ?? `Item ${index + 1}`}
+       itemIndex={index}
+       notes={item.notes}
+       onClose={() => setDialogIsOpen(false)}
+       dispatch={dispatch}
+     />
    </>

```

Through this, we've seen the general flow of adding new data into a reducer-based component; we should now be up-to-date with [the step-2 branch](https://github.com/RedRoverK12/variant-todo/tree/step-2). We're also now set up to start seeing a few problems with this naive approach: in the upcoming steps, we'll talk about and resolve them.