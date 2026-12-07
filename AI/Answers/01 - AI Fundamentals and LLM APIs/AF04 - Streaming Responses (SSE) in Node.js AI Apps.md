# AF04. Streaming Responses (SSE) in Node.js AI Apps

**Interview Answer (Simple):**
LLMs can take 5–15 seconds to generate a full response, which feels broken if the user stares at a blank spinner. With **Streaming**, the LLM sends tokens one by one as they are generated, and your Node.js/Express backend forwards them to React in real time using **Server-Sent Events (SSE)** (`Content-Type: text/event-stream`). This drops **TTFT (Time To First Token)** to under 1 second, just like ChatGPT.

**Key Points:**
- **SSE vs WebSockets:** SSE is simpler for AI chat because streaming is one-way (server -> browser) over standard HTTP.
- **Express Headers:** Set `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`, and disable Nginx buffering (`X-Accel-Buffering: no`).
- **Frontend Consumption:** Use `fetch()` + `response.body.getReader()` + `TextDecoder` in React to append chunks smoothly.
- **Client Disconnect:** Listen to `req.on("close", ...)` to abort the LLM stream and stop wasting tokens if the user closes the tab.

**Example:**
```js
app.get("/api/chat/stream", async (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");

  const stream = await openai.chat.completions.create({
    model: "gpt-4o-mini",
    messages: [{ role: "user", content: req.query.q }],
    stream: true
  });

  for await (const chunk of stream) {
    const token = chunk.choices[0]?.delta?.content || "";
    if (token) res.write(`data: ${JSON.stringify({ token })}\n\n`);
  }
  res.end();
});
```

**Hindi Summary:**
Poora AI answer aane ka wait karne ke bajay **Streaming (SSE)** se tokens turant React frontend par bhejte hain—jisse Time To First Token < 1 second ho jaata hai aur ChatGPT jaisa live typing effect milta hai.
