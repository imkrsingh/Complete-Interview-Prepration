# TP03. Typing React Components (Props, Events, useState, useRef, Children)

**Interview Answer (Simple):**
In modern React + TypeScript, type component props with a `type` or `interface` directly on the function parameter (prefer this over `React.FC`). Use **`React.ReactNode`** for `children`, **`React.ChangeEvent<HTMLInputElement>`** / **`React.FormEvent`** for events, explicit generics **`useState<User | null>(null)`** when initial state is `null`, and **`useRef<HTMLInputElement>(null)`** for DOM refs.

**Key Points:**
- **Props + Native HTML Props:** Extend `React.ComponentPropsWithoutRef<"button">` so your custom `<Button />` inherits `onClick`, `disabled`, etc. automatically.
- **`React.ReactNode` vs `JSX.Element`:** Always use `React.ReactNode` for `children` (accepts strings, numbers, JSX, `null`, arrays).
- **Avoid `React.FC`:** Modern React types plain functions cleanly and supports Generic components (`function List<T>(props: ListProps<T>)`) easily.

**Example:**
```tsx
type ButtonProps = React.ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "ghost";
  children: React.ReactNode;
};

export function Button({ variant = "primary", children, ...rest }: ButtonProps) {
  return <button data-variant={variant} {...rest}>{children}</button>;
}
```

**Hindi Summary:**
React mein props ke liye `interface`/`type` use karein (`React.FC` avoid karein), `children` ke liye `ReactNode`, DOM refs ke liye `useRef<HTMLInputElement>(null)`, aur native props inherit karne ke liye `ComponentPropsWithoutRef<"button">` use karein.
