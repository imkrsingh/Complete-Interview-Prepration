# GQ07. Pagination in GraphQL (Offset vs Cursor-Based / Relay Connections)

**Interview Answer (Simple):**
1. **Offset-Based (`limit`, `offset`):** Simple for page numbers, but suffers from duplicate/skipped items if new records are inserted while scrolling, and slows down at deep offsets.
2. **Cursor-Based (Relay Connection Spec — Recommended):** Uses an opaque cursor (`after`, `first`) pointing to a specific item, returning `edges` (`node` + `cursor`) and `pageInfo` (`hasNextPage`, `endCursor`). Works consistently for infinite scroll and real-time feeds.

**Example:**
```graphql
type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

type PostConnection {
  edges: [PostEdge!]!
  pageInfo: PageInfo!
}
```

**Hindi Summary:**
**Offset pagination** (`limit`/`offset`) simple hai par real-time data mein rows skip/duplicate ho sakti hain. **Cursor-based pagination (Relay Connection)** `after` cursor aur `pageInfo.hasNextPage` use karta hai — infinite scroll ke liye best hai.
