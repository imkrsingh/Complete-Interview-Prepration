# RX04. What is Action, Reducer and Store?

**Interview Answer (Simple):**
- **Action:** An action is a plain JS object that describes what happened in the application.
- **Reducer:** A reducer is a pure function that takes the current state and an action, and returns a new state.
- **Store:** The store holds the entire application state and manages state updating using reducers.

**In one line:**
Action tells what happened, reducer decides how state changes, store holds the state.

**Example:**
```js
// Action
const incrementAction = { type: "counter/increment" };

// Reducer
function counterReducer(state = { count: 0 }, action) {
  if (action.type === "counter/increment") {
    return { count: state.count + 1 };
  }
  return state;
}
```

**Hindi Summary:**
**Action** ek plain JS object hai jo batata hai ki app mein kya hua; **Reducer** ek pure function hai jo current state aur action lekar nayi state return karta hai; aur **Store** poore app ki state ko hold aur manage karta hai.
