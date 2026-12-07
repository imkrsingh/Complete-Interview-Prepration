# TP01. tsconfig.json Important Options (strict, target, moduleResolution)

**Interview Answer (Simple):**
`tsconfig.json` controls how TypeScript type-checks and compiles your project. The most important flag is **`"strict": true`**, which turns on `strictNullChecks`, `noImplicitAny`, and `strictFunctionTypes` together. Other key settings: **`target`** (output JS version like `ES2022`), **`module` & `moduleResolution`** (`NodeNext` for Node.js ESM/CJS, `Bundler` for Next.js/Vite), **`noUncheckedIndexedAccess`** (safer array/object lookups), and **`skipLibCheck: true`** (faster builds).

**Key Points:**
- **`strict: true`:** Always enable in new projects—catches `null`/`undefined` bugs early.
- **`noUncheckedIndexedAccess: true`:** Makes `arr[0]` have type `T | undefined` instead of blindly `T`.
- **`noEmit: true`:** Used when Next.js/Vite/esbuild handles bundling and `tsc` is used only for type checking (`tsc --noEmit`).
- **`paths`:** Configures `@/*` import aliases.

**Example:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true
  }
}
```

**Hindi Summary:**
`tsconfig.json` mein `"strict": true` sabse zaroori setting hai (`strictNullChecks` + `noImplicitAny` on karta hai). Node.js ke liye `NodeNext` aur Next.js/Vite ke liye `Bundler` moduleResolution use karte hain.
