Make sure you're on the `step-4` branch or your local equivalent!
# List rerenders
While going from step 3 to step 4, we managed to improve our item rerenders, but each change _still_ caused the overall _list_ to rerender:
![2024-08-05 17-04-00](https://github.com/user-attachments/assets/14225878-6c55-4049-9781-be6c17c38edc)
Why is this happening?

Well, the only store state that `TodoList` depends on now are the indices of our list:
```typescript
  const indices = useTodoState(state => state.map((_, i) => i));
```

Let's see what we get when we log out the indices
```diff
  const indices = useTodoState(state => state.map((_, i) => i));
+ console.log(indices);
```
Checking the console.log, you'll notice that we get _two_ results; that's React.StrictMode kicking in. 

What happens if we capture these two values into local variables? To do this, right click on each value in the console, and select `store as global variable`. This will give you a couple of temporary variables storing those values. With those in hand, we can test them for equality, e.g.
```javascript
temp0 === temp1
```
which will spit out `false`. Oh dear.

`useTodoState` detects changes using `Object.is`, which compares non-primitives via reference equality. If subsequent runs of its selector return values that satisfy `Object.is` equality, no rerenders happen. The problem is, in our `indices` selector, we're generating a _brand new_ array every time it runs.

# Reselect
To remedy this problem, we'll pull in a tried-and-true solution: `reselect`.
```
yarn add reselect
```
Reselect was written for use with Redux, but its API is simple enough to be used with many libraries, including Zustand.

It'll be easier to explain by doing, so let's make a new file: `src/todo/selectors.ts`
```typescript
// src/todo/selectors.ts
import { createSelector } from "reselect";
import { TodoState } from "./reducer";

export const selectRoot = (state: TodoState) => state;
export const selectTodoIndices = createSelector(selectRoot, root =>
  root.map((_, i) => i)
);
```
We defined two functions: `selectRoot` and `selectIndices`. 
* Obviously, `selectRoot` just takes and returns a `TodoState`.
* `selectIndices` is defined using `createSelector`: it will pass the _result_ from `selectRoot` into the lambda we passed as its second argument, which, in this case, is the same as the current selector for `indices`.

If we go back to `TodoList`, we can replace that lambda:
```diff
// src/todo/list.tsx
- const indices = useTodoState(state => state.map((_, i) => i));
+ const indices = useTodoState(selectTodoIndices);
```
But it won't have notable effect. We need to tweak how we're grabbing those indices to prevent rerenders.
# Memoizing
`createSelector` has one main superpower: it remembers the last arguments it received, and only reruns its lambda if one of its input values change. At present, `selectTodoIndices` takes the root state as the input, which will cause the lambda to run whenever any part of the state changes. Can we do better?

Well, what if we add this selector to the mix?
```typescript
// src/todo/selectors.ts
const selectTodoLength = createSelector(selectRoot, root => root.length);
```
This selector would have to run on every change of our root value, but numbers work off of _value equality_, which means, if we swap out our implementation of `selectTodoIndices` to use only the _length_ of our root state, we'll only change the index list when the length actually changes.
```diff
// src/todo/selectors.ts
-export const selectTodoIndices = createSelector(selectRoot, root =>
-  root.map((_, i) => i)
-);
+export const selectTodoIndices = createSelector(selectTodoLength, length => {
+ const result: number[] = [];
+ for (let i = 0; i < length; i++) {
+   result.push(i);
+ }
+ return result;
+});
```

# Results
If we now look at our devtools, we can see that our list now only renders when adding or deleting items, rather than on every change:
![2024-08-06 17-27-08](https://github.com/user-attachments/assets/133456d3-b5f1-468f-912f-c5c1b0befbfd)
Similarly, pulling out those values from duplicate console.logs will actually return the _same_ value now.

We _could_ start pulling out other selectors for the items themselves, but there's one inconvenience there: we'd need to use the index arguments, too. We'll handle that problem next time.

Once we remove the index console.log, we should be up to the `step-4` branch!
```diff
// src/todo/list.tsx
- console.log(indices);
``` 