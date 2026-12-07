# TP06. Migrating a JavaScript Project to TypeScript Step by Step

**Interview Answer (Simple):**
You should never rewrite an entire production JavaScript codebase to TypeScript in one giant PR. Migrate **incrementally**:
1. Add `tsconfig.json` with **`"allowJs": true`** and `"strict": false` first so existing `.js` files keep running.
2. Rename leaf utility files and shared models/DTOs from `.js` -> `.ts` first (bottom-up).
3. Install `@types/node`, `@types/express`, `@types/react` and add `tsc --noEmit` to CI.
4. Gradually enable strict flags (`noImplicitAny`, `strictNullChecks`, then `"strict": true`) folder by folder.

**Key Points:**
- **Bottom-Up Order:** Migrate `utils/` and `types/` first, then services/DB models, then routes/components last.
- **Avoid `@ts-ignore`:** If stuck temporarily, use `@ts-expect-error` with a `TODO` comment—because `@ts-expect-error` warns you once the error is fixed.
- **JSDoc Bridge:** You can even enable `checkJs: true` with JSDoc `@type` comments before renaming files.

**Example:**
```text
Step 1: tsconfig.json (allowJs: true, strict: false)
Step 2: Migrate utils & shared types (.js -> .ts)
Step 3: Enable strictNullChecks & noImplicitAny
Step 4: Full "strict": true + tsc --noEmit in GitHub Actions CI
```

**Hindi Summary:**
JS se TS migration ek saath nahi, **step-by-step** karte hain: pehle `allowJs: true` lagayein, phir bottom-up (`utils -> services -> routes/UI`) `.ts` mein convert karein, aur end mein `"strict": true` on karein.
