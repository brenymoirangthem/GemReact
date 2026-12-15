# GemReact – LLM-Powered Multimodal AI Assistant

GemReact is a full-stack AI-powered chat application built using React.js, Node.js, Express.js, MongoDB and Google Gemini API. It allows users to interact with an AI assistant, upload images, ask questions about PDF documents and maintain conversation history.

The application also implements Retrieval-Augmented Generation (RAG), allowing users to ask questions based on information extracted from their uploaded documents.

## Features

- **AI-Powered Chat:** Generate intelligent responses using Google Gemini API.
- **Real-Time Streaming:** Display AI responses progressively instead of waiting for the entire response.
- **Conversation History:** Store and retrieve previous conversations using MongoDB.
- **LLM Integration:** Use Google Gemini as the language model for conversational responses.
- **PDF Question Answering:** Upload PDF documents and ask questions about their contents.
- **RAG Pipeline:** Extract, chunk, embed and retrieve relevant document information to provide context-aware answers.
- **Semantic Search:** Generate document embeddings using Hugging Face Transformers and retrieve relevant chunks using MongoDB Atlas Vector Search.
- **Image Understanding:** Upload images and ask questions about their contents using Gemini's multimodal capabilities.
- **AI Tools:** Includes calculator and date/time utilities.
- **Mock AI Mode:** Supports development and testing without consuming Gemini API quota.

## Retrieval-Augmented Generation (RAG)

GemReact uses a RAG pipeline to answer questions based on uploaded PDF documents.

The process works as follows:

1. The user uploads a PDF document.
2. The backend extracts text from the PDF.
3. The extracted text is divided into smaller overlapping chunks.
4. Hugging Face Transformers generates vector embeddings using `Xenova/all-MiniLM-L6-v2`.
5. The document chunks and their embeddings are stored in MongoDB.
6. When the user asks a question, the system generates an embedding for the query.
7. MongoDB Atlas Vector Search retrieves relevant document chunks.
8. The retrieved information is added to the prompt sent to Gemini.
9. Gemini generates a response using the retrieved document context.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API and backend services |
| Google Gemini API | LLM-powered response generation |
| MongoDB | Conversation and document storage |
| Mongoose | MongoDB object modelling |
| Hugging Face Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Document and query embeddings |
| MongoDB Atlas Vector Search | Semantic document retrieval |
| Multer | File upload handling |
| PDF Parse | PDF text extraction |

## System Architecture

### 1. AI Chat Flow

1. The user enters a message in the React interface.
2. The frontend sends the request to the Express backend.
3. Previous conversation messages are retrieved from MongoDB.
4. The backend prepares the conversation context.
5. Google Gemini generates the response.
6. The response is sent back to the frontend, including through the streaming endpoint when requested.

### 2. PDF and RAG Flow

1. PDF upload through the frontend.
2. Backend file validation and text extraction.
3. Text chunking with overlap.
4. Embedding generation.
5. Storage of chunks and embeddings in MongoDB.
6. Semantic retrieval through MongoDB Atlas Vector Search.
7. Retrieved context is passed to Gemini.
8. Gemini generates a document-based answer.

### 3. Image Processing Flow

1. The user uploads an image.
2. The backend validates the uploaded file.
3. Image data is converted into Base64.
4. The image and user's question are sent to Gemini.
5. Gemini generates a response based on the image.

## Project Structure

```text
GemReact/
│
├── src/
│   ├── Components/
│   │   ├── Main/
│   │   └── Sidebar/
│   ├── Context/
│   │   └── Context.jsx
│   ├── Config/
│   ├── assets/
│   ├── App.jsx
│   └── main.jsx
│
├── server/
│   ├── config/
│   │   ├── db.js
│   │   └── gemini.js
│   ├── models/
│   │   ├── chat.js
│   │   ├── Conversation.js
│   │   └── DocumentChunk.js
│   ├── tools/
│   │   ├── calculator.js
│   │   ├── datetime.js
│   │   └── index.js
│   ├── utils/
│   │   ├── embedding.js
│   │   ├── pdfExtractor.js
│   │   ├── pdfStore.js
│   │   ├── retriever.js
│   │   ├── textChunker.js
│   │   └── cosineSimilarity.js
│   ├── server.js
│   └── package.json
│
├── package.json
├── vite.config.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB Atlas account
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/brenymoirangthem/GemReact.git
cd GemReact
```

If using the LLM-upgrade branch:

```bash
git checkout llm-upgrade
```

### 2. Install frontend dependencies

```bash
npm install
```

Create a `.env` file in the project root:

```env
VITE_API_BASE_URL=http://localhost:5000
```

### 3. Install backend dependencies

```bash
cd server
npm install
```

Create a `.env` file inside the server directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
MOCK_AI=true
```

Use `MOCK_AI=false` when you want to test actual Gemini responses with a valid API key.

Never upload your API keys or database credentials to GitHub.

### 4. Configure MongoDB Atlas Vector Search

Create a Vector Search index named `vector_index` on the `documentchunks` collection.

The embedding field uses 384 dimensions and cosine similarity.

The vector index is required for PDF semantic retrieval.

### 5. Start the backend

From the server directory:

```bash
npm run dev
```

### 6. Start the frontend

Open another terminal in the project root:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/conversations` | Fetch conversations |
| POST | `/api/conversations` | Create a conversation |
| GET | `/api/conversations/:id/messages` | Retrieve messages |
| DELETE | `/api/conversations/:id` | Delete a conversation |
| POST | `/api/chat` | Standard AI chat |
| POST | `/api/chat/stream` | Streaming AI chat |
| POST | `/api/chat/pdf` | Ask questions about PDFs |
| POST | `/api/chat/image` | Ask questions about images |
| POST | `/api/upload/pdf` | Upload and process PDF documents |
| DELETE | `/api/documents/:documentId` | Delete document chunks |
| POST | `/api/tools/execute` | Execute supported tools |

## Current Limitations

- Actual Gemini responses require a valid API key and available API quota.
- Mock AI mode simulates responses and does not perform actual LLM reasoning.
- PDF semantic retrieval requires a properly configured MongoDB Atlas Vector Search index.
- Scanned PDFs without extractable text are not supported by the current extraction pipeline.
- Tool detection is implemented through application-side logic rather than Gemini native function calling.

## Future Improvements

- Improve RAG retrieval accuracy.
- Add user authentication and personalized conversation management.
- Integrate Gemini native function calling.
- Support OCR for scanned PDF documents.
- Add more AI-powered tools and capabilities.
- Improve application performance and error handling.

## Author

**Breny Moirangthem**

GitHub: https://github.com/brenymoirangthem

---

If you find this project useful, feel free to give it a star!
