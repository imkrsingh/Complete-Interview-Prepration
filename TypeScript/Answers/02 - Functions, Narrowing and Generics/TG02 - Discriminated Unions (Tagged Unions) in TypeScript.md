# TG02. Discriminated Unions (Tagged Unions) in TypeScript

**Interview Answer (Simple):**
A **Discriminated Union** is a union of object types that all share one common literal property (the "tag" or "discriminant"), like `status: "loading" | "success" | "error"` or `type: "LOGIN" | "LOGOUT"`. When you `switch` or `if` on that shared tag, TypeScript automatically knows which exact fields exist in each branch—making API responses, Redux reducers, and React state super clean and bug-free.

**Key Points:**
- **Eliminates Impossible States:** Instead of `{ loading: boolean; data?: User; error?: string }`, each state has only its valid fields.
- **Exhaustive Checking:** Pair with `never` in the `default` branch so adding a new state forces you to handle it everywhere.

**Example:**
```ts
type ApiState<T> =
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function render(state: ApiState<string>) {
  switch (state.status) {
    case "loading": return "Loading...";
    case "success": return state.data; // `data` is guaranteed!
    case "error":   return state.message; // `message` is guaranteed!
  }
}
```

**Hindi Summary:**
Discriminated Union mein har object type ke paas ek common literal tag (jaise `status: "success" | "error"`) hota hai. `switch` lagate hi TypeScript khud samajh jaata hai ki us branch mein kaunse fields available hain.
