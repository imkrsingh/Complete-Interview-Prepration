# AL02. Document Loaders and Text Splitters (Chunking)

**Interview Answer (Simple):**
Before an LLM can answer questions over your PDFs, Notion docs, or web pages, you must load and split them. **Document Loaders** (like `PDFLoader`, `CheerioWebBaseLoader`, `CSVLoader`) extract raw text along with metadata (`source`, `pageNumber`). Because PDFs are too big for one prompt—and embedding a whole 100-page book loses accuracy—**Text Splitters** (like `RecursiveCharacterTextSplitter`) break documents into smaller **chunks** (e.g., 500–1000 characters) with a small **overlap** (100–200 characters) so context isn't cut mid-sentence.

**Key Points:**
- **Metadata Preservation:** Always keep `fileId`, `page`, and `tenantId` in chunk metadata for citations and access control.
- **`RecursiveCharacterTextSplitter`:** Tries splitting by paragraphs (`\n\n`), then lines (`\n`), then spaces—keeping sentences intact.
- **Chunk Overlap:** 10–20% overlap prevents losing meaning when an important fact sits right on a boundary.

**Example:**
```js
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 800,
  chunkOverlap: 150
});
const chunks = await splitter.createDocuments([pdfText], [{ source: "policy.pdf" }]);
```

**Hindi Summary:**
Document Loaders PDF/Web/CSV se text aur metadata nikalte hain. Text Splitters us bade text ko chhote chunks (500–1000 chars) + thode overlap ke saath todte hain taaki embedding aur search accurate rahe.
