# AE04. Multimodal AI (Vision, Audio Transcription and PDF Extraction)

**Interview Answer (Simple):**
Modern LLMs (like **GPT-4o** and **Gemini**) are **Multimodal**—they understand text, images, audio, and PDFs natively, not just plain text. In Node.js apps, you can send **base64 images or S3 URLs** for receipt/invoice OCR and UI bug analysis, use **Whisper / Gemini Audio** for voice-to-text meeting summaries, and combine multimodal vision models with RAG to parse **scanned PDFs, charts, and complex tables** where normal text extractors fail.

**Key Points:**
- **Vision (Image Input):** Resize/compress images before sending to save tokens and latency.
- **Audio (STT & TTS):** Transcribe meetings/voice notes with Whisper or Gemini, then run summarization/RAG on the transcript.
- **Scanned PDFs:** Standard `pdf-parse` fails on scanned images; convert pages to images and extract structured JSON with a Vision LLM.

**Example:**
```js
const res = await openai.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "Extract total amount and date from this receipt as JSON." },
      { type: "image_url", image_url: { url: presignedS3Url } }
    ]
  }]
});
```

**Hindi Summary:**
Multimodal AI text ke saath **Images, Audio aur Scanned PDFs** bhi samajhta hai. Receipt OCR, voice meeting summarizer, aur charts/tables wale PDFs parse karne ke liye Vision/Audio models use karte hain.
