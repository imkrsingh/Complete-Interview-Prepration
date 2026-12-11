# RC22. List & Key (Why Index as Key is Bad), Components, Error Boundaries and Suspense

**Interview Answer (Simple):**
- **Components in React:** Components are the core building blocks of the UI, created in two main ways: **Function Component** (modern way) and **Class Component** (older way).
- **List & Key:** **List** is used to show multiple items (`map()`), and **Key** is a unique identifier (`item.id`) for each item so React's Reconciliation tracks updates accurately. Never use array `index` as `key` on dynamic lists (causes state bugs on insert/delete/sort).
- **Error Boundaries & `<Suspense>`:** Error Boundaries catch render errors in child components and show a fallback UI; `<Suspense>` shows a loading fallback for lazy-loaded components.

**Example:**
```jsx
<ErrorBoundary fallback={<p>Something went wrong.</p>}>
  <Suspense fallback={<Spinner />}>
    {users.map((u) => <UserCard key={u.id} user={u} />)}
  </Suspense>
</ErrorBoundary>
```

**Hindi Summary:**
Components UI ke building blocks hain (Function/Class). List render karte waqt har item ko unique `key` (`item.id`) dena zaroori hai (`index` nahi). Error Boundary crash pakadta hai aur Suspense lazy loading spinner dikhata hai.
