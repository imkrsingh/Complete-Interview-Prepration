# MP4. Designing Chat-Notification Schema in MongoDB

**Interview Answer (Simple):**
For a chat app, I use two main collections: `conversations` and `messages`, instead of embedding all messages inside one conversation document. A busy chat can have thousands of messages and easily hit MongoDB's 16MB limit, so keeping messages in their own collection scales cleanly. For notifications, I keep a separate `notifications` collection with `userId`, `isRead`, and a compound index so unread counts load fast.

**Key Points:**
- `conversations` stores `participants`, `lastMessage`, and `updatedAt` for the inbox list.
- `messages` stores `conversationId`, `senderId`, `text`, and `createdAt` for infinite scroll.
- Index `messages` on `{ conversationId: 1, createdAt: -1 }` for fast pagination.
- Index `notifications` on `{ userId: 1, isRead: 1, createdAt: -1 }` for quick unread badges.

**Example:**
```js
const messageSchema = new mongoose.Schema({
  conversationId: { type: mongoose.Schema.Types.ObjectId, required: true },
  senderId: { type: mongoose.Schema.Types.ObjectId, required: true },
  text: { type: String, required: true }
}, { timestamps: true });
messageSchema.index({ conversationId: 1, createdAt: -1 });
```

**Hindi Summary:**
Chat me `conversations` aur `messages` alag collections rakhte hain taaki 16MB limit na hit ho.
`conversationId` aur `createdAt` par compound index se chat history aur unread notifications fast load hote hain.
