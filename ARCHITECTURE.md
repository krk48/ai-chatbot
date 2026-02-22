# Frontend-Backend Connection Architecture

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         WEB BROWSER                             │
│                    (http://localhost:5173)                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           CHATBOT (React Frontend)                       │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │ ChatPage Component                                  │ │  │
│  │  │ - Message display & input                           │ │  │
│  │  │ - Conversation management                           │ │  │
│  │  │ - User interactions                                 │ │  │
│  │  └────────────────┬────────────────────────────────────┘ │  │
│  │                   │                                       │  │
│  │  ┌────────────────▼────────────────────────────────────┐ │  │
│  │  │ Chat Service (chatService.js)                       │ │  │
│  │  │ - sendMessage(message, conversationId)              │ │  │
│  │  │ - getChatHistory(conversationId)                    │ │  │
│  │  │ - getConversations()                                │ │  │
│  │  │ - clearChatHistory(conversationId)                  │ │  │
│  │  │ - getStatus()                                       │ │  │
│  │  └────────────────┬────────────────────────────────────┘ │  │
│  │                   │                                       │  │
│  │  ┌────────────────▼────────────────────────────────────┐ │  │
│  │  │ Axios HTTP Client                                   │ │  │
│  │  │ Base URL: http://localhost:8000                     │ │  │
│  │  │ Headers: Content-Type: application/json             │ │  │
│  │  └────────────────┬────────────────────────────────────┘ │  │
│  └─────────────────────┼──────────────────────────────────────┘  │
└─────────────────────────┼─────────────────────────────────────────┘
                          │
                          │ HTTP/REST
                          │
┌─────────────────────────▼─────────────────────────────────────────┐
│               TECHCORP AGENT (Python Backend)                     │
│            (http://localhost:8000 - FastAPI)                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │          FastAPI Application (main.py)                   │   │
│  │                                                          │   │
│  │  Routes:                                                │   │
│  │  ├─ POST /chat ..................... Chat endpoint     │   │
│  │  ├─ GET /history/{conv_id} ........ Get history       │   │
│  │  ├─ GET /conversations ........... List all convs      │   │
│  │  ├─ POST /clear_history .......... Clear history       │   │
│  │  ├─ GET /status .................. System status       │   │
│  │  ├─ GET /health .................. Health check        │   │
│  │  └─ GET /docs .................... API documentation   │   │
│  │                                                          │   │
│  │  CORS: Allow all origins (configured for dev)           │   │
│  └────────────┬──────────┬─────────────────────────────────┘   │
│               │          │                                      │
│  ┌────────────▼──────┐  │                                      │
│  │ TechCorp Agent    │  │                                      │
│  │ - answer_question │  │                                      │
│  │ - search_context  │  │                                      │
│  └───────────┬───────┘  │                                      │
│              │          │                                      │
│  ┌──────────▼────┐  ┌──▼──────────────┐                       │
│  │ RAG Pipeline  │  │ Chat History    │                       │
│  │ - Retrieval   │  │ - JSON storage  │                       │
│  │ - Chunking    │  │ - File-based    │                       │
│  │ - Embedding   │  │ - In-memory     │                       │
│  └────────┬──────┘  └─────────────────┘                       │
│           │                                                   │
│  ┌────────▼──────────────────────────────┐                   │
│  │ Vector Database (Chroma)              │                   │
│  │ - Stores embeddings                   │                   │
│  │ - Similarity search                   │                   │
│  │ - Query retrieval                     │                   │
│  └─────────────────────────────────────┬─┘                   │
│                                        │                     │
│                                ┌───────▼────────┐            │
│                                │ Vector Records │            │
│                                │ (chroma_db/)   │            │
│                                └────────────────┘            │
└────────────────────────────────────────────────────────────────┘
                          │
                          │ Ollama HTTP
                          │
┌─────────────────────────▼─────────────────────────────────────────┐
│                    OLLAMA LLM ENGINE                              │
│                 (http://localhost:11434)                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Model: qwen2:0.5b (or other Ollama models)              │   │
│  │ Function: Generate answers from context                  │   │
│  │ Protocol: REST API calls                                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

## Request-Response Flow

### 1. User sends a message

```
Step 1: User Input
  User types message in ChatPage
  ↓
Step 2: Frontend Processing
  ChatPage.handleSendMessage()
  ├─ Add user message to local state
  ├─ Clear input field
  ├─ Set loading state
  └─ Call sendMessage(inputValue, conversationId)
  ↓
Step 3: API Call
  POST http://localhost:8000/chat
  Headers: {
    'Content-Type': 'application/json'
  }
  Body: {
    "message": "What are the company policies?",
    "conversation_id": "abc-123-def-456",
    "include_sources": true
  }
  ↓
Step 4: Backend Processing
  @app.post("/chat")
  async def chat(request: ChatRequest)
  ├─ Validate agent is ready
  ├─ Get/create conversation
  ├─ Add user message to history
  ├─ Call agent.answer_question()
  ├─ Extract answer and sources
  ├─ Save to history
  └─ Return ChatResponse
  ↓
Step 5: Agent Processing (inside TechCorpAgent)
  agent.answer_question(message)
  ├─ Search relevant documents (RAG)
  │  ├─ Query to Chroma vector DB
  │  └─ Retrieve top 3 matching documents
  │
  ├─ Build context from retrieved docs
  ├─ Call Ollama with prompt
  │  ├─ System prompt
  │  ├─ Conversation history
  │  └─ Retrieved context
  │
  └─ Return formatted answer + sources
  ↓
Step 6: Response to Frontend
  Response (200 OK): {
    "conversation_id": "abc-123-def-456",
    "response": "Based on our policies...",
    "sources": [
      {
        "title": "Company Policies",
        "category": "HR",
        "content": "...",
        "similarity_score": 0.95
      }
    ],
    "timestamp": "2026-02-22T10:30:00.000000",
    "message_count": 2
  }
  ↓
Step 7: Frontend Display
  handleSendMessage() processes response
  ├─ Store conversation ID (if new)
  ├─ Create botMessage object
  ├─ Add to messages state
  ├─ Trigger animation
  └─ Scroll to bottom
  ↓
Step 8: User sees bot response
  ChatPage displays message with
  ├─ Bot avatar
  ├─ Response text
  ├─ Timestamp
  └─ Animation (fade in)
```

## Data Models

### Frontend → Backend (Request)

#### ChatRequest
```typescript
{
  message: string,              // User's question
  conversation_id?: string,     // UUID of conversation (null for new)
  include_sources?: boolean     // Include source documents (default: true)
}
```

#### ClearHistoryRequest
```typescript
{
  conversation_id?: string      // If null, clears all conversations
}
```

### Backend → Frontend (Response)

#### ChatResponse
```typescript
{
  conversation_id: string,      // UUID of conversation
  response: string,             // Agent's answer
  sources: [{                   // Retrieved documents
    title: string,
    category: string,
    content: string,
    similarity_score: number
  }],
  timestamp: string,            // ISO timestamp
  message_count: number         // Total messages in conversation
}
```

#### HistoryResponse
```typescript
{
  conversation_id: string,
  messages: [{
    role: "user" | "assistant",
    content: string,
    timestamp: string
  }],
  created_at: string,
  message_count: number
}
```

## Configuration Files

### Frontend Configuration
- **`.env`**: Environment variables
  ```
  VITE_API_URL=http://localhost:8000
  ```

- **`vite.config.js`**: Vite bundler config
- **`package.json`**: Dependencies and scripts

### Backend Configuration
- **`backend/main.py`**: FastAPI app with routes
- **`requirements.txt`**: Python dependencies
- **`run.ps1`**: Startup script

## Error Handling

### Frontend Error Handling
```javascript
try {
  const response = await sendMessage(message, conversationId);
  if (response.success) {
    // Display bot response
  } else {
    // Show error message to user
  }
} catch (error) {
  // Network/unexpected error
}
```

### Backend Error Handling
```python
@app.exception_handler(HTTPException)
async def http_exception_handler(request, exc):
    return {
        "error": exc.detail,
        "status_code": exc.status_code,
        "timestamp": datetime.now().isoformat()
    }
```

## State Management

### Frontend State (ChatPage)
```javascript
const [messages, setMessages] = useState([])           // Chat messages
const [inputValue, setInputValue] = useState('')       // Input field
const [isLoading, setIsLoading] = useState(false)      // Loading indicator
const [conversationId, setConversationId] = useState(null)  // Active conversation
const [snackbar, setSnackbar] = useState({})           // Error/success notifications
```

### Backend State (main.py)
```python
conversation_history: Dict[str, List[Dict]] = {}  # In-memory history
agent: TechCorpAgent = None                       # Agent instance
rag_pipeline: RAGPipeline = None                  # RAG instance
HISTORY_FILE = Path("./database/chat_history.json")  # Persistent storage
```

## Security Considerations

### Current Development Setup
- ✅ CORS: All origins allowed (for development)
- ✅ HTTPS: Not used (local development)
- ✅ Authentication: Not implemented
- ✅ Rate limiting: Not implemented

### Production Recommendations
- [ ] Restrict CORS to frontend domain only
- [ ] Enable HTTPS with proper certificates
- [ ] Implement user authentication (JWT/OAuth)
- [ ] Add rate limiting to prevent abuse
- [ ] Validate and sanitize all inputs
- [ ] Use environment variables for sensitive data

## Performance Considerations

### Frontend Optimization
- ✅ React 19 with latest optimizations
- ✅ Framer Motion for smooth animations
- ✅ Material-UI for responsive UI
- ✅ Axios for HTTP client with interceptors
- Potential: Add message pagination for long chats

### Backend Optimization
- ✅ FastAPI async/await for concurrency
- ✅ Chroma vector DB for fast similarity search
- ✅ Ollama local LLM (no API latency)
- Potential: Connection pooling, caching, databases

## Integration Checklist

- [x] API URL configured in frontend (.env)
- [x] Endpoints aligned between frontend and backend
- [x] Conversation ID tracking implemented
- [x] Error handling on both sides
- [x] CORS configured for development
- [x] Environment variables setup
- [x] Health check endpoints available
- [x] Chat history persistence working
- [x] Startup scripts created
- [x] Documentation complete

---

**This architecture provides a clean separation of concerns between the user interface (frontend) and business logic (backend), with well-defined REST API contracts for communication.**
