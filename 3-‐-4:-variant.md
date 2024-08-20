Last time, we optimized our renders by moving from `useReducer` to a `zustand` store on our `step-3` branch. This time, we'll switch things up by adding a new feature.

# Multiple Todo States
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
If we're going to make more use of discriminated unions, let's pull a helper library for them: `variant`. We'll also be adding a date picker, so we'll pull in `date-fns` and the relevant package from MUI X.
```
yarn add variant date-fns @mui/x-date-pickers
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

# Adding states
Now let's actually make our user-facing change. Our current definition for a `TodoItem` is:
```typescript
// src/todo/types.ts
export type TodoItem = {
  isDone: boolean;
  title: string | undefined;
  notes: string[];
};
```
`title` and `notes` can stay as they are; we want swap out `isDone` for our new set of states. We'll call our new variant `TodoItemStatus`:
```typescript
// src/todo/types.ts
export const TodoItemStatus = variantModule({
})
export type TodoItemStatus<T extends TypeNames<typeof TodoItemStatus> = undefined> =
 VariantOf<typeof TodoItemStatus, T>;
```

Next, let's add empty variants for each of our four states:
```typescript
// src/todo/types.ts
export const TodoItemStatus = variantModule({
  todo: {},
  onHold: {},
  sleep: {},
  done: {}
})
```
Since `sleep` has a payload, namely, the date it's sleeping until, we'll replace that with a call to `fields`:
```diff
// src/todo/types.ts
export const TodoItemStatus = variantModule({
  todo: {},
  onHold: {},
- sleep: {},
+ sleep: fields<{until: Date}>(),
  done: {}
})
```
We'll swap out `isDone` for our a property of our new type:
```diff
// src/todo/types.ts
export type TodoItem = {
- isDone: boolean;
+ status: TodoItemStatus;
  title: string | undefined;
  notes: string[];
};
```
Which will provoke some type errors. Let's fix the one in this file:
```diff
// src/todo/types.ts
export const emptyItem: TodoItem = {
- isDone: true,
+ status: TodoItemStatus.todo(),
  title: undefined,
  notes: [],
};
```
## Updating the Reducer
In `src/todo/reducer.ts`, we need to split up `userToggledItem` into two new actions: one to set the overall status, and another to set the date we should wait until. This is pretty straightforward, given the ability to access property types in Typescript.
```diff
// src/todo/reducer.ts
- userToggledItem: fields<{ index: number }>(),
+ userSelectedStatus: fields<{ index: number, status: TodoItemStatus["type"] }>(),
+ userSetSleepUntilDate: fields<{ index: number, date: Date }>(),
```
This causes some more type errors down in the `todoReducer` implementation. Let's first remove the `userToggledItem` handler:
```diff
// src/todo/reducer.ts
-   userToggledItem: ({ index }) =>
-     state.map((item, ind) =>
-       ind === index ? { ...item, isDone: !item.isDone } : item
-     ),
```
And where it was, we'll add two new handlers. To handle `userSelectedStatus`, we'll use another helper from `variant`: `matchLiteral`. This function has the same feel as `match`, but works on strings, rather than on objects. We'll want to copy over the `state.map` code from other actions while we're at it: 
```typescript
// src/todo/reducer.ts
    userSelectedStatus: ({ index, status }) => 
      state.map((item, ind) =>
        ind === index ? matchLiteral(status, {}) : item
      ),
```
Now we need to add handlers for each possible status:
```typescript
// src/todo/reducer.ts
    userSelectedStatus: ({ index, status }) =>
      state.map((item, ind) =>
        ind === index
          ? matchLiteral(status, {
              todo: () => {},
              onHold: () => {},
              sleep: () => {},
              done: () => {},
            })
          : item
      ),
```
For each of these cases, we return an updated item:
```typescript
// src/todo/reducer.ts
    userSelectedStatus: ({ index, status }) =>
      state.map((item, ind) =>
        ind === index
          ? matchLiteral(status, {
              todo: () => ({ ...item, status: TodoItemStatus.todo() }),
              onHold: () => ({ ...item, status: TodoItemStatus.onHold() }),
              sleep: () => ({ ...item, status: TodoItemStatus.sleep() }),
              done: () => ({ ...item, status: TodoItemStatus.done() }),
            })
          : item
      ),
```
You'll notice that the implementation I provided above still has a type error. We need to provide a value for the `until` property somehow. We _could_ just use `new Date()`, but then our reducer would be impure, since its results would depend on when it was run. An alternative is to tweak our action creator to include a timestamp instead.

`fields` is not magic. As far as we've used it, its definition amounts to:
```typescript
function fields<T>() {
  return (input: T) => input
}
```
This means that it's perfectly legitimate to replace fields with an alternative function to tweak our result; the important thing is just that it returns an object of some kind. In this case, we can replace our definition of `userSelectedStatus` with:
```typescript
// src/todo/reducer.ts
- userSelectedStatus: fields<{
-   index: number;
-   status: TodoItemStatus["type"];
- }>(),
+ userSelectedStatus: (args: {
+   index: number;
+   status: TodoItemStatus["type"];
+ }) => ({ ...args, timestamp: new Date() }),
```
Now, when we create an `userSelectedStatus` action, we'll automatically add the timestamp property to it. We can now access it in our handler to fix that type error:
```typescript
// src/todo/reducer.ts
    userSelectedStatus: ({ index, status, timestamp }) =>
      state.map((item, ind) =>
        ind === index
          ? matchLiteral(status, {
              todo: () => ({ ...item, status: TodoItemStatus.todo() }),
              onHold: () => ({ ...item, status: TodoItemStatus.onHold() }),
              sleep: () => ({
                ...item,
                status: TodoItemStatus.sleep({ until: timestamp }),
              }),
              done: () => ({ ...item, status: TodoItemStatus.done() }),
            })
          : item
      ),
```

Now we need to add another handler for `userSetSleepUntilDate`. This should only have an effect if our item is currently in the `sleep` state, which gives us an opportunity to show off another matching helper from `variant`: `matcher`. `matcher` is a builder-pattern approach to handling variant cases. First, let's get the map for the handler down, along with the initial `matcher` call:
```typescript
// src/todo/reducer.ts
    userSetSleepUntilDate: ({ index, date }) =>
      state.map((item, ind) => (ind === index ? matcher(item.status) : item)),[
```
Off of `matcher`, we can use the `when` method to match cases. Let's see what that looks like for the main case we want to handle, `sleep`:
```typescript
// src/todo/reducer.ts
    userSetSleepUntilDate: ({ index, date }) =>
      state.map((item, ind) =>
        ind === index ? matcher(item.status).when(["sleep"], () => {}) : item
      ),
```
To access the value out of a `matcher`, we can use the `complete` method:
```typescript
// src/todo/reducer.ts
    userSetSleepUntilDate: ({ index, date }) =>
      state.map((item, ind) =>
        ind === index
          ? matcher(item.status)
              .when(["sleep"], () => {})
              .complete()
          : item
      ),
```
"What complete method?" you ask? Well, we're getting a type error about that now because we have _not_, in fact, handled all possible cases of our variant, which is where `matcher` puts its type-safety. If we handle our other possible statuses, that little issue will resolve itself. `matcher`'s main appeal is that we can do that with one call to `when`, like so:
```typescript
// src/todo/reducer.ts
    userSetSleepUntilDate: ({ index, date }) =>
      state.map((item, ind) =>
        ind === index
          ? matcher(item.status)
              .when(["sleep"], () => {})
              .when(["todo", "onHold", "done"], () => {})
              .complete()
          : item
      ),
```
Now we just need to return our (non-)updated `item`s:
```typescript
// src/todo/reducer.ts
    userSetSleepUntilDate: ({ index, date }) =>
      state.map((item, ind) =>
        ind === index
          ? matcher(item.status)
              .when(["sleep"], () => ({
                ...item,
                status: TodoItemStatus.sleep({ until: date }),
              }))
              .when(["todo", "onHold", "done"], () => item)
              .complete()
          : item
      ),
```
## Updating the Components
Now we need to update `src/todo/entry.tsx`. First, let's rename the `IsDone` component to `Status`:
```diff
// src/todo/entry.tsx
-       <IsDone index={index} />
+       <Status index={index} />
...
-const IsDone: React.FC<{ index: number }> = ({ index }) => {
-const Status: React.FC<{ index: number }> = ({ index }) => {
```
This component will now be where we select one of our four possible statuses, so we'll need to grab `status.type` off of our item:
```diff
// src/todo/entry.tsx
- const isDone = useTodoState(s => s[index].isDone);
+ const status = useTodoState(s => s[index].status.type);
```
Now we'll swap out our `Checkbox` for a `Select`:
```diff
// src/todo/entry.tsx
-   <Checkbox
-     checked={isDone}
-     onChange={() => dispatch(TodoAction.userToggledItem({ index }))}
-   />
+   <Select
+     autoWidth
+     value={status}
+     size="small"
+     onChange={s =>
+       dispatch(
+         TodoAction.userSelectedStatus({
+           index,
+           status: s.target.value as typeof status,
+         })
+       )
+     }
+   >
+     <MenuItem value="todo">Todo</MenuItem>
+     <MenuItem value="onHold">On Hold</MenuItem>
+     <MenuItem value="sleep">Sleep</MenuItem>
+     <MenuItem value="done">Done</MenuItem>
+   </Select>
```
(You'll note the cast in our new action. MUI's event here also handles a browser autofill, which _could_ be any string. Here we just cast to move along, but this is one of the reasons we don't use MUI's select directly in production code.)

We also need to add a way to select the date when we're in the `sleep` status. We _could_ handle this inside of the `Status` component, but that would cause the select to rerender when we pick a date; not the biggest deal, but why rerender what's not needed?

Instead, we'll add a new component, `SleepUntil`, to our entry row:
```diff
// src/todo/entry.tsx
export const TodoEntry: React.FC<{
  index: number;
}> = memo(({ index }) => {
  ...
      <Grid item>
        <Status index={index} />
      </Grid>
+     <Grid item>
+       <SleepUntil index={index} />
+     </Grid>
      <Grid item flex={1}>
        <Title index={index} />
      </Grid>
  ...
});

const Status: React.FC<{ index: number }> = ({ index }) => {
  ...
};

+const SleepUntil: React.FC<{ index: number }> = ({ index }) => {
+ return <></>;
+};
```
Now, we'll use `matcher` again to pull out the `untilDate` out of the `sleep` variant, returning undefined otherwise:
```typescript
// src/todo/entry.tsx
const SleepUntil: React.FC<{ index: number }> = ({ index }) => {
  const untilDate = useTodoState(s =>
    matcher(s[index].status)
      .when(["sleep"], ({ until }) => until)
      .when(["todo", "onHold", "done"], () => undefined)
      .complete()
  );
  return <></>;
};
```
Before we can actually render a date picker, we'll need to add the date-fns adapter to the top of our app:
```diff
// src/App.tsx
import { AdapterDateFns } from "@mui/x-date-pickers/AdapterDateFnsV3";

function App() {
  return (
+   <LocalizationProvider dateAdapter={AdapterDateFns}>
      <Grid container flexDirection="row" width="100%" height="100vh" gap={2}>
        ...
      </Grid>
+   </LocalizationProvider>
  );
}
```
Now we can go back to `SleepUntil`, and conditionally render a `DatePicker`
```typescript
// src/todo/entry.tsx
const SleepUntil: React.FC<{ index: number }> = ({ index }) => {
  const untilDate = useTodoState(s =>
    matcher(s[index].status)
      .when(["sleep"], ({ until }) => until)
      .when(["todo", "onHold", "done"], () => undefined)
      .complete()
  );
  const dispatch = useTodoDispatch();
  if (untilDate === undefined) return <></>;
  return (
    <DatePicker
      slotProps={{ textField: { size: "small" } }}
      sx={theme => ({ width: theme.spacing(20) })}
      value={untilDate}
      onChange={date =>
        date && dispatch(TodoAction.userSetSleepUntilDate({ index, date }))
      }
    />
  );
};
```

With that, we've successfully incorporated `variant` into our app, adding a new feature along the way! We're now up-to-date with the `step-4` branch. Next time, we'll do some code cleanup.