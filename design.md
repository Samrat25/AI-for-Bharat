# System Design Document
## RepoSense AI

**Version:** 1.0  
**Date:** February 12, 2026  
**Status:** Production Ready

---

## 1. System Architecture Overview

RepoSense AI is a cloud-native, AI-powered GitHub repository intelligence platform built on AWS infrastructure. The system enables developers and students to understand, analyze, and interact with codebases through natural language using Large Language Models and Retrieval Augmented Generation (RAG).

### 1.1 Architecture Principles

- **Microservices Architecture:** Independent services for scalability and fault isolation
- **Event-Driven Design:** Asynchronous processing via SQS/SNS for heavy operations
- **API-First Approach:** RESTful APIs with GraphQL for complex queries
- **Serverless-First:** Lambda for event-driven workloads, EKS for stateful services
- **Infrastructure as Code:** Terraform for reproducible deployments
- **Security by Design:** Zero-trust architecture with IAM roles and encryption at rest/transit

### 1.2 Core Technology Stack

- **Frontend:** Next.js 14 (App Router), React 18, TailwindCSS, Zustand
- **Backend:** Node.js (Express) + FastAPI (Python) for AI workloads
- **AI/ML:** AWS Bedrock (Claude 3.5 Sonnet), LangChain, OpenSearch Vector Engine
- **Databases:** DynamoDB (metadata), OpenSearch (vectors), S3 (raw files)
- **Infrastructure:** AWS EKS, Lambda, API Gateway, CloudFront, Route53
- **DevOps:** GitHub Actions, Docker, Terraform, AWS CDK

---

## 2. High-Level Architecture Diagram Explanation

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                    │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  Next.js Frontend (CloudFront + S3)                          │      │
│  │  - Repository Dashboard    - AI Chat Interface               │      │
│  │  - Code Analysis View     - Metrics & Insights             │      │
│  └──────────────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ HTTPS/WSS
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       API GATEWAY LAYER                                  │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  AWS API Gateway + ALB                                        │      │
│  │  - JWT Authentication    - Rate Limiting    - CORS           │      │
│  └──────────────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER (EKS)                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐        │
│  │ Auth Service    │  │ Repo Service    │  │ AI Service       │        │
│  │ (Node.js)       │  │ (Node.js)       │  │ (FastAPI)        │        │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐        │
│  │ Indexing Svc    │  │ Analytics Svc   │  │ Webhook Handler  │        │
│  │ (FastAPI)       │  │ (Node.js)       │  │ (Lambda)         │        │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘        │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                         AI PROCESSING LAYER                               │
│  ┌─────────────────────────────────────────────────────────────┐        │
│  │  AWS Bedrock (Claude 3.5 Sonnet)                            │        │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │        │
│  │  │ LangChain    │  │ Embedding    │  │ RAG Pipeline │     │        │
│  │  │ Orchestrator │  │ Generator    │  │ Engine       │     │        │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │        │
│  └─────────────────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                      │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐        │
│  │ DynamoDB        │  │ OpenSearch      │  │ S3               │        │
│  │ - User data     │  │ - Vector store  │  │ - Raw repos      │        │
│  │ - Repo metadata │  │ - Code chunks   │  │ - Embeddings     │        │
│  │ - Sessions      │  │ - Embeddings    │  │ - Logs           │        │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘        │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL INTEGRATIONS                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐        │
│  │ GitHub API      │  │ CloudWatch      │  │ SNS/SQS          │        │
│  │ - Webhooks      │  │ - Monitoring    │  │ - Event Bus      │        │
│  │ - REST API      │  │ - Logging       │  │ - Async Jobs     │        │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘        │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Architecture Flow

1. **User Request:** Frontend sends authenticated requests via CloudFront
2. **API Gateway:** Routes to appropriate microservice, validates JWT, applies rate limits
3. **Application Services:** Process business logic, orchestrate AI operations
4. **AI Layer:** Executes RAG pipeline, generates embeddings, queries LLM
5. **Data Layer:** Persists metadata (DynamoDB), vectors (OpenSearch), files (S3)
6. **Response:** Streams back to client via WebSocket or HTTP response

---

## 3. Component-Level Design

### 3.1 Frontend Components (Next.js)


**Architecture Pattern:** Server Components + Client Components with App Router

```
app/
├── (auth)/
│   ├── login/
│   └── callback/
├── dashboard/
│   ├── page.tsx              # Server Component
│   ├── RepoList.tsx          # Client Component
│   └── layout.tsx
├── repo/[id]/
│   ├── page.tsx
│   ├── ChatInterface.tsx     # Client Component with streaming
│   ├── CodeViewer.tsx
│   └── MetricsPanel.tsx
├── api/
│   ├── auth/route.ts
│   └── webhooks/route.ts
└── layout.tsx
```

**Key Components:**

- **ChatInterface:** Real-time AI chat with streaming responses via Server-Sent Events
- **CodeViewer:** Syntax-highlighted code display with line references from AI responses
- **RepoList:** Paginated repository list with search and filters
- **MetricsPanel:** Real-time repository health metrics and insights

**State Management:** Zustand for client state, React Query for server state caching

### 3.2 Backend Services

#### 3.2.1 Auth Service (Node.js + Express)

**Responsibilities:**
- OAuth integration with GitHub
- JWT token generation and validation
- Session management
- User profile management

**Endpoints:**
```
POST   /auth/login          # Initiate GitHub OAuth
GET    /auth/callback       # OAuth callback handler
POST   /auth/refresh        # Refresh JWT token
POST   /auth/logout         # Invalidate session
GET    /auth/me             # Get current user
```

**Dependencies:** DynamoDB (user sessions), GitHub OAuth API


#### 3.2.2 Repository Service (Node.js + Express)

**Responsibilities:**
- Repository CRUD operations
- GitHub API integration
- Repository metadata management
- Access control validation

**Endpoints:**
```
GET    /repos                    # List user repositories
POST   /repos                    # Add repository for indexing
GET    /repos/:id                # Get repository details
DELETE /repos/:id                # Remove repository
POST   /repos/:id/sync           # Trigger re-indexing
GET    /repos/:id/stats          # Get repository statistics
```

**Data Model (DynamoDB):**
```json
{
  "PK": "REPO#<repo_id>",
  "SK": "METADATA",
  "repoId": "uuid",
  "githubUrl": "string",
  "owner": "string",
  "name": "string",
  "userId": "string",
  "indexStatus": "pending|indexing|completed|failed",
  "lastIndexedAt": "timestamp",
  "fileCount": "number",
  "language": "string",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

#### 3.2.3 AI Service (FastAPI + Python)

**Responsibilities:**
- Natural language query processing
- RAG pipeline orchestration
- Context assembly from vector search
- LLM prompt engineering and execution
- Response streaming

**Endpoints:**
```
POST   /ai/chat                 # Send chat message (streaming)
POST   /ai/analyze              # Analyze code snippet
POST   /ai/explain              # Explain code functionality
POST   /ai/suggest              # Get code suggestions
GET    /ai/history/:sessionId   # Get chat history
```


**Core Logic Flow:**
```python
async def process_chat_query(query: str, repo_id: str, session_id: str):
    # 1. Retrieve conversation history
    history = await get_chat_history(session_id)
    
    # 2. Generate query embedding
    query_embedding = await bedrock_embeddings.embed_query(query)
    
    # 3. Vector similarity search in OpenSearch
    relevant_chunks = await opensearch.search(
        index=f"repo-{repo_id}",
        vector=query_embedding,
        k=10,
        filters={"language": "python"}
    )
    
    # 4. Assemble context from retrieved chunks
    context = assemble_context(relevant_chunks)
    
    # 5. Build prompt with context and history
    prompt = build_rag_prompt(query, context, history)
    
    # 6. Stream LLM response
    async for chunk in bedrock_client.stream_chat(prompt):
        yield chunk
    
    # 7. Store conversation in DynamoDB
    await store_message(session_id, query, response)
```

#### 3.2.4 Indexing Service (FastAPI + Python)

**Responsibilities:**
- Clone repositories from GitHub
- Parse and chunk code files
- Generate embeddings via AWS Bedrock
- Store vectors in OpenSearch
- Update indexing status

**Processing Pipeline:**
```python
async def index_repository(repo_id: str, github_url: str):
    # 1. Clone repository to temporary directory
    repo_path = await clone_repo(github_url)
    
    # 2. Extract and filter code files
    code_files = extract_code_files(repo_path, 
        extensions=['.py', '.js', '.ts', '.java', '.go'])
    
    # 3. Chunk files with overlap
    chunks = []
    for file in code_files:
        file_chunks = chunk_code_file(
            file, 
            chunk_size=1000, 
            overlap=200
        )
        chunks.extend(file_chunks)
    
    # 4. Generate embeddings in batches
    embeddings = await bedrock_embeddings.embed_documents(
        [chunk.content for chunk in chunks],
        batch_size=25
    )
    
    # 5. Store in OpenSearch with metadata
    await opensearch.bulk_index(
        index=f"repo-{repo_id}",
        documents=[{
            "content": chunk.content,
            "embedding": embedding,
            "file_path": chunk.file_path,
            "language": chunk.language,
            "start_line": chunk.start_line,
            "end_line": chunk.end_line
        } for chunk, embedding in zip(chunks, embeddings)]
    )
    
    # 6. Upload raw files to S3
    await s3.upload_directory(repo_path, f"repos/{repo_id}/")
    
    # 7. Update status in DynamoDB
    await update_repo_status(repo_id, "completed")
```


#### 3.2.5 Analytics Service (Node.js + Express)

**Responsibilities:**
- Repository health metrics calculation
- Code quality analysis
- Usage analytics tracking
- Dashboard data aggregation

**Endpoints:**
```
GET    /analytics/repo/:id/health      # Repository health score
GET    /analytics/repo/:id/complexity  # Code complexity metrics
GET    /analytics/usage                # Platform usage statistics
GET    /analytics/popular              # Most queried repositories
```

#### 3.2.6 Webhook Handler (AWS Lambda)

**Responsibilities:**
- Process GitHub webhook events
- Trigger re-indexing on push events
- Handle PR comments for AI reviews
- Update repository metadata

**Supported Events:**
- `push`: Trigger incremental re-indexing
- `pull_request`: Analyze PR changes
- `repository`: Update metadata
- `installation`: Handle app installation

---

## 4. Data Flow Design

### 4.1 Repository Indexing Flow

```
User adds repo → Repo Service → SQS Queue → Indexing Service
                                                    ↓
                                            Clone from GitHub
                                                    ↓
                                            Parse & Chunk Files
                                                    ↓
                                            Generate Embeddings (Bedrock)
                                                    ↓
                                    ┌───────────────┴───────────────┐
                                    ↓                               ↓
                            Store in OpenSearch              Upload to S3
                                    ↓                               ↓
                            Update DynamoDB Status ←────────────────┘
                                    ↓
                            Notify User (SNS → Email/WebSocket)
```


### 4.2 AI Chat Query Flow

```
User sends query → API Gateway → AI Service
                                      ↓
                              Validate session & repo access
                                      ↓
                              Generate query embedding (Bedrock)
                                      ↓
                              Vector search (OpenSearch)
                                      ↓
                              Retrieve top-k relevant chunks
                                      ↓
                              Assemble context + history
                                      ↓
                              Build RAG prompt
                                      ↓
                              Stream LLM response (Bedrock)
                                      ↓
                              Store conversation (DynamoDB)
                                      ↓
                              Stream to client (SSE/WebSocket)
```

### 4.3 GitHub Webhook Flow

```
GitHub Event → API Gateway → Lambda Handler
                                    ↓
                            Verify webhook signature
                                    ↓
                            Parse event payload
                                    ↓
                    ┌───────────────┴───────────────┐
                    ↓                               ↓
            Push Event                      PR Event
                    ↓                               ↓
        Publish to SQS                  Trigger AI Review
                    ↓                               ↓
        Indexing Service                AI Service
                    ↓                               ↓
        Incremental Index               Post PR Comment
```

---

## 5. AI & RAG Architecture Design

### 5.1 RAG Pipeline Architecture

The Retrieval Augmented Generation pipeline is the core of RepoSense AI's intelligence layer.


**Pipeline Stages:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    1. CODE INGESTION                             │
│  GitHub Repo → Clone → Parse → Filter → Chunk → Metadata        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    2. EMBEDDING GENERATION                       │
│  Code Chunks → Bedrock Titan Embeddings → 1536-dim vectors      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    3. VECTOR STORAGE                             │
│  Vectors + Metadata → OpenSearch k-NN Index                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    4. QUERY PROCESSING                           │
│  User Query → Embed Query → Vector Search → Retrieve Chunks     │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    5. CONTEXT ASSEMBLY                           │
│  Ranked Chunks → Rerank → Deduplicate → Format Context          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    6. PROMPT ORCHESTRATION                       │
│  System Prompt + Context + History + Query → Final Prompt       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    7. LLM INFERENCE                              │
│  Bedrock Claude 3.5 Sonnet → Stream Response                    │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Code Ingestion Pipeline

**File Filtering Strategy:**
```python
SUPPORTED_EXTENSIONS = {
    'python': ['.py'],
    'javascript': ['.js', '.jsx', '.ts', '.tsx'],
    'java': ['.java'],
    'go': ['.go'],
    'rust': ['.rs'],
    'cpp': ['.cpp', '.hpp', '.cc', '.h'],
}

IGNORED_PATTERNS = [
    'node_modules/', 'venv/', '__pycache__/', 
    '.git/', 'dist/', 'build/', '*.min.js'
]
```


**Chunking Strategy:**

- **Chunk Size:** 1000 tokens (~750 words)
- **Overlap:** 200 tokens to preserve context across boundaries
- **Method:** Semantic chunking based on AST (Abstract Syntax Tree)
  - Functions/methods as atomic units
  - Classes with their methods
  - Preserve imports and dependencies

```python
def chunk_code_file(file_path: str, chunk_size: int = 1000, overlap: int = 200):
    """
    Chunk code file using AST-aware splitting
    """
    tree = ast.parse(file_content)
    chunks = []
    
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.ClassDef)):
            chunk = {
                'content': ast.unparse(node),
                'type': type(node).__name__,
                'name': node.name,
                'file_path': file_path,
                'start_line': node.lineno,
                'end_line': node.end_lineno,
                'language': detect_language(file_path)
            }
            chunks.append(chunk)
    
    return chunks
```

### 5.3 Embedding Generation

**Model:** Amazon Titan Embeddings G1 - Text v1.2
- **Dimensions:** 1536
- **Max Input:** 8192 tokens
- **Batch Size:** 25 documents per request

**Embedding Process:**
```python
import boto3

bedrock_runtime = boto3.client('bedrock-runtime', region_name='us-east-1')

async def generate_embeddings(texts: List[str]) -> List[List[float]]:
    embeddings = []
    
    for batch in chunk_list(texts, batch_size=25):
        response = bedrock_runtime.invoke_model(
            modelId='amazon.titan-embed-text-v1',
            body=json.dumps({
                'inputText': batch
            })
        )
        
        result = json.loads(response['body'].read())
        embeddings.extend(result['embedding'])
    
    return embeddings
```


### 5.4 Vector Storage (OpenSearch)

**Index Configuration:**
```json
{
  "settings": {
    "index": {
      "knn": true,
      "knn.algo_param.ef_search": 512
    }
  },
  "mappings": {
    "properties": {
      "content": { "type": "text" },
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimil",
          "engine": "nmslib",
          "parameters": {
            "ef_construction": 512,
            "m": 16
          }
        }
      },
      "file_path": { "type": "keyword" },
      "language": { "type": "keyword" },
      "chunk_type": { "type": "keyword" },
      "start_line": { "type": "integer" },
      "end_line": { "type": "integer" },
      "repo_id": { "type": "keyword" }
    }
  }
}
```

**Search Query:**
```python
def vector_search(query_embedding: List[float], repo_id: str, k: int = 10):
    query = {
        "size": k,
        "query": {
            "bool": {
                "must": [
                    {
                        "knn": {
                            "embedding": {
                                "vector": query_embedding,
                                "k": k
                            }
                        }
                    }
                ],
                "filter": [
                    {"term": {"repo_id": repo_id}}
                ]
            }
        },
        "_source": ["content", "file_path", "start_line", "end_line", "language"]
    }
    
    return opensearch_client.search(index="code-chunks", body=query)
```

### 5.5 Context Assembly

**Reranking Strategy:**
- Use cross-encoder model for semantic reranking
- Boost recent files and frequently accessed code
- Deduplicate overlapping chunks


```python
def assemble_context(chunks: List[Dict], max_tokens: int = 4000) -> str:
    """
    Assemble context from retrieved chunks with smart truncation
    """
    # 1. Rerank chunks using cross-encoder
    reranked = rerank_chunks(chunks)
    
    # 2. Deduplicate overlapping content
    deduplicated = deduplicate_chunks(reranked)
    
    # 3. Format with file paths and line numbers
    context_parts = []
    token_count = 0
    
    for chunk in deduplicated:
        formatted = f"""
File: {chunk['file_path']} (lines {chunk['start_line']}-{chunk['end_line']})
Language: {chunk['language']}
```{chunk['language']}
{chunk['content']}
```
"""
        chunk_tokens = count_tokens(formatted)
        
        if token_count + chunk_tokens > max_tokens:
            break
            
        context_parts.append(formatted)
        token_count += chunk_tokens
    
    return "\n\n".join(context_parts)
```

### 5.6 Prompt Orchestration

**System Prompt Template:**
```python
SYSTEM_PROMPT = """You are RepoSense AI, an expert code analysis assistant. You help developers understand and work with their GitHub repositories.

Your capabilities:
- Explain code functionality and architecture
- Answer questions about specific files or functions
- Suggest improvements and identify potential issues
- Provide code examples and best practices

Guidelines:
- Always reference specific files and line numbers when discussing code
- Provide concise, accurate answers based on the repository context
- If information is not in the context, clearly state that
- Format code snippets with proper syntax highlighting
- Be helpful, precise, and developer-friendly

Repository Context:
{context}

Conversation History:
{history}

User Question: {query}

Provide a detailed, accurate response based on the repository context above."""
```


### 5.7 LLM Inference (AWS Bedrock)

**Model:** Claude 3.5 Sonnet
- **Max Tokens:** 200K context window
- **Output:** 4096 max tokens
- **Temperature:** 0.7 for balanced creativity
- **Streaming:** Server-Sent Events for real-time responses

**Inference Implementation:**
```python
import boto3
import json

bedrock_runtime = boto3.client('bedrock-runtime', region_name='us-east-1')

async def stream_llm_response(prompt: str):
    """
    Stream LLM response using AWS Bedrock
    """
    request_body = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 4096,
        "temperature": 0.7,
        "messages": [
            {
                "role": "user",
                "content": prompt
            }
        ]
    }
    
    response = bedrock_runtime.invoke_model_with_response_stream(
        modelId='anthropic.claude-3-5-sonnet-20241022-v2:0',
        body=json.dumps(request_body)
    )
    
    for event in response['body']:
        chunk = json.loads(event['chunk']['bytes'])
        
        if chunk['type'] == 'content_block_delta':
            yield chunk['delta']['text']
        elif chunk['type'] == 'message_stop':
            break
```

**Cost Optimization:**
- Cache frequently accessed embeddings
- Implement prompt compression for long contexts
- Use streaming to reduce perceived latency
- Monitor token usage per request

---

## 6. Database Design

### 6.1 DynamoDB Schema

**Table: Users**
```
PK: USER#<user_id>
SK: PROFILE

Attributes:
- userId: string (UUID)
- githubId: string
- email: string
- username: string
- avatarUrl: string
- accessToken: string (encrypted)
- refreshToken: string (encrypted)
- createdAt: timestamp
- lastLoginAt: timestamp
```


**Table: Repositories**
```
PK: REPO#<repo_id>
SK: METADATA

Attributes:
- repoId: string (UUID)
- userId: string
- githubUrl: string
- owner: string
- name: string
- description: string
- language: string
- stars: number
- indexStatus: string (pending|indexing|completed|failed)
- fileCount: number
- totalLines: number
- lastIndexedAt: timestamp
- createdAt: timestamp
- updatedAt: timestamp

GSI1:
- PK: USER#<user_id>
- SK: REPO#<created_at>
```

**Table: ChatSessions**
```
PK: SESSION#<session_id>
SK: MESSAGE#<timestamp>

Attributes:
- sessionId: string (UUID)
- userId: string
- repoId: string
- messageId: string
- role: string (user|assistant)
- content: string
- tokens: number
- timestamp: timestamp

GSI1:
- PK: USER#<user_id>#REPO#<repo_id>
- SK: timestamp
```

**Table: IndexingJobs**
```
PK: JOB#<job_id>
SK: STATUS

Attributes:
- jobId: string (UUID)
- repoId: string
- status: string (queued|processing|completed|failed)
- progress: number (0-100)
- filesProcessed: number
- totalFiles: number
- errorMessage: string
- startedAt: timestamp
- completedAt: timestamp
```

### 6.2 OpenSearch Indices

**Index: code-chunks**
- Purpose: Store code embeddings and metadata
- Shards: 5 primary, 1 replica
- Refresh Interval: 30s

**Index: repo-metadata**
- Purpose: Full-text search on repository descriptions
- Shards: 2 primary, 1 replica


### 6.3 S3 Bucket Structure

```
reposense-ai-storage/
├── repos/
│   └── <repo_id>/
│       ├── raw/                    # Cloned repository files
│       ├── embeddings/             # Cached embeddings
│       └── metadata.json           # Repository metadata
├── logs/
│   ├── indexing/
│   └── ai-queries/
└── backups/
    └── dynamodb/
```

**Lifecycle Policies:**
- Raw repos: Transition to Glacier after 90 days
- Logs: Delete after 30 days
- Embeddings: Keep in Standard storage

---

## 7. API Design

### 7.1 REST API Endpoints

**Base URL:** `https://api.reposense.ai/v1`

**Authentication:** Bearer token (JWT) in Authorization header

#### Auth Endpoints

```
POST   /auth/login
Request: { "provider": "github" }
Response: { "authUrl": "https://github.com/login/oauth/authorize?..." }

GET    /auth/callback?code=<code>
Response: { "accessToken": "jwt...", "refreshToken": "jwt...", "user": {...} }

POST   /auth/refresh
Request: { "refreshToken": "jwt..." }
Response: { "accessToken": "jwt..." }

POST   /auth/logout
Request: { "refreshToken": "jwt..." }
Response: { "success": true }
```

#### Repository Endpoints

```
GET    /repos
Query: ?page=1&limit=20&sort=updated_at&order=desc
Response: {
  "repos": [...],
  "pagination": { "page": 1, "limit": 20, "total": 45 }
}

POST   /repos
Request: {
  "githubUrl": "https://github.com/user/repo",
  "autoIndex": true
}
Response: {
  "repoId": "uuid",
  "status": "pending",
  "message": "Repository added for indexing"
}

GET    /repos/:id
Response: {
  "repoId": "uuid",
  "name": "repo-name",
  "owner": "username",
  "indexStatus": "completed",
  "fileCount": 234,
  "lastIndexedAt": "2026-02-12T10:30:00Z",
  ...
}

DELETE /repos/:id
Response: { "success": true }

POST   /repos/:id/sync
Response: { "jobId": "uuid", "status": "queued" }
```


#### AI Endpoints

```
POST   /ai/chat
Request: {
  "repoId": "uuid",
  "sessionId": "uuid",
  "message": "Explain the authentication flow",
  "stream": true
}
Response: Server-Sent Events stream
data: {"type": "token", "content": "The"}
data: {"type": "token", "content": " authentication"}
data: {"type": "done", "messageId": "uuid"}

GET    /ai/sessions/:sessionId/history
Response: {
  "messages": [
    {
      "messageId": "uuid",
      "role": "user",
      "content": "...",
      "timestamp": "2026-02-12T10:30:00Z"
    },
    ...
  ]
}

POST   /ai/analyze
Request: {
  "repoId": "uuid",
  "filePath": "src/auth/login.ts",
  "analysisType": "complexity|security|performance"
}
Response: {
  "analysis": {...},
  "suggestions": [...]
}
```

#### Analytics Endpoints

```
GET    /analytics/repos/:id/health
Response: {
  "healthScore": 85,
  "metrics": {
    "codeQuality": 90,
    "documentation": 75,
    "testCoverage": 80,
    "dependencies": 85
  }
}

GET    /analytics/usage
Response: {
  "totalQueries": 1234,
  "totalRepos": 45,
  "avgResponseTime": 2.3,
  "topLanguages": ["Python", "JavaScript", "Go"]
}
```

### 7.2 WebSocket API

**Endpoint:** `wss://api.reposense.ai/ws`

**Connection:**
```javascript
const ws = new WebSocket('wss://api.reposense.ai/ws?token=<jwt>');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'subscribe',
    channel: 'repo-updates',
    repoId: 'uuid'
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // Handle real-time updates
};
```

**Message Types:**
- `indexing-progress`: Real-time indexing status
- `chat-response`: Streaming AI responses
- `repo-update`: Repository metadata changes


---

## 8. DevOps & Deployment Architecture

### 8.1 CI/CD Pipeline (GitHub Actions)

**Workflow: Build and Deploy**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run linting
        run: npm run lint
      
      - name: Type check
        run: npm run type-check

  build-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Next.js
        run: |
          npm ci
          npm run build
      
      - name: Upload to S3
        run: |
          aws s3 sync ./out s3://reposense-frontend-${{ github.ref_name }}
      
      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_ID }} \
            --paths "/*"

  build-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build and push Docker images
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          # Auth Service
          docker build -t $ECR_REGISTRY/reposense-auth:$IMAGE_TAG ./services/auth
          docker push $ECR_REGISTRY/reposense-auth:$IMAGE_TAG
          
          # Repo Service
          docker build -t $ECR_REGISTRY/reposense-repo:$IMAGE_TAG ./services/repo
          docker push $ECR_REGISTRY/reposense-repo:$IMAGE_TAG
          
          # AI Service
          docker build -t $ECR_REGISTRY/reposense-ai:$IMAGE_TAG ./services/ai
          docker push $ECR_REGISTRY/reposense-ai:$IMAGE_TAG
          
          # Indexing Service
          docker build -t $ECR_REGISTRY/reposense-indexing:$IMAGE_TAG ./services/indexing
          docker push $ECR_REGISTRY/reposense-indexing:$IMAGE_TAG

  deploy-eks:
    needs: build-backend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure kubectl
        run: |
          aws eks update-kubeconfig --name reposense-cluster --region us-east-1
      
      - name: Deploy to EKS
        env:
          IMAGE_TAG: ${{ github.sha }}
        run: |
          kubectl set image deployment/auth-service \
            auth=$ECR_REGISTRY/reposense-auth:$IMAGE_TAG
          kubectl set image deployment/repo-service \
            repo=$ECR_REGISTRY/reposense-repo:$IMAGE_TAG
          kubectl set image deployment/ai-service \
            ai=$ECR_REGISTRY/reposense-ai:$IMAGE_TAG
          kubectl set image deployment/indexing-service \
            indexing=$ECR_REGISTRY/reposense-indexing:$IMAGE_TAG
          
          kubectl rollout status deployment/auth-service
          kubectl rollout status deployment/repo-service
          kubectl rollout status deployment/ai-service
          kubectl rollout status deployment/indexing-service
```


### 8.2 Docker Configuration

**Auth Service Dockerfile:**
```dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**AI Service Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 8.3 Kubernetes Deployment

**Auth Service Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
  namespace: reposense
spec:
  replicas: 3
  selector:
    matchLabels:
      app: auth-service
  template:
    metadata:
      labels:
        app: auth-service
    spec:
      containers:
      - name: auth
        image: <ECR_REGISTRY>/reposense-auth:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: auth-secrets
              key: jwt-secret
        - name: GITHUB_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: github-oauth
              key: client-id
        - name: GITHUB_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: github-oauth
              key: client-secret
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: auth-service
  namespace: reposense
spec:
  selector:
    app: auth-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: ClusterIP
```


**AI Service Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-service
  namespace: reposense
spec:
  replicas: 5
  selector:
    matchLabels:
      app: ai-service
  template:
    metadata:
      labels:
        app: ai-service
    spec:
      containers:
      - name: ai
        image: <ECR_REGISTRY>/reposense-ai:latest
        ports:
        - containerPort: 8000
        env:
        - name: AWS_REGION
          value: "us-east-1"
        - name: OPENSEARCH_ENDPOINT
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: opensearch-endpoint
        resources:
          requests:
            memory: "1Gi"
            cpu: "1000m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ai-service-hpa
  namespace: reposense
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 8.4 Infrastructure as Code (Terraform)

**Main Infrastructure:**
```hcl
# terraform/main.tf

terraform {
  required_version = ">= 1.5"
  
  backend "s3" {
    bucket = "reposense-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
    encrypt = true
  }
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# EKS Cluster
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "reposense-cluster"
  cluster_version = "1.28"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    general = {
      desired_size = 3
      min_size     = 2
      max_size     = 10

      instance_types = ["t3.large"]
      capacity_type  = "ON_DEMAND"
    }
    
    ai_workloads = {
      desired_size = 2
      min_size     = 1
      max_size     = 5

      instance_types = ["c5.2xlarge"]
      capacity_type  = "SPOT"
      
      labels = {
        workload = "ai"
      }
      
      taints = [{
        key    = "workload"
        value  = "ai"
        effect = "NoSchedule"
      }]
    }
  }
}

# DynamoDB Tables
resource "aws_dynamodb_table" "users" {
  name           = "reposense-users"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "PK"
  range_key      = "SK"

  attribute {
    name = "PK"
    type = "S"
  }

  attribute {
    name = "SK"
    type = "S"
  }

  ttl {
    attribute_name = "ttl"
    enabled        = true
  }

  point_in_time_recovery {
    enabled = true
  }

  tags = {
    Environment = "production"
    Service     = "reposense"
  }
}

resource "aws_dynamodb_table" "repositories" {
  name           = "reposense-repositories"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "PK"
  range_key      = "SK"

  attribute {
    name = "PK"
    type = "S"
  }

  attribute {
    name = "SK"
    type = "S"
  }

  attribute {
    name = "GSI1PK"
    type = "S"
  }

  attribute {
    name = "GSI1SK"
    type = "S"
  }

  global_secondary_index {
    name            = "GSI1"
    hash_key        = "GSI1PK"
    range_key       = "GSI1SK"
    projection_type = "ALL"
  }

  point_in_time_recovery {
    enabled = true
  }
}

# OpenSearch Domain
resource "aws_opensearch_domain" "main" {
  domain_name    = "reposense-search"
  engine_version = "OpenSearch_2.11"

  cluster_config {
    instance_type          = "r6g.xlarge.search"
    instance_count         = 3
    zone_awareness_enabled = true
    
    zone_awareness_config {
      availability_zone_count = 3
    }
  }

  ebs_options {
    ebs_enabled = true
    volume_size = 100
    volume_type = "gp3"
  }

  encrypt_at_rest {
    enabled = true
  }

  node_to_node_encryption {
    enabled = true
  }

  domain_endpoint_options {
    enforce_https       = true
    tls_security_policy = "Policy-Min-TLS-1-2-2019-07"
  }

  advanced_security_options {
    enabled                        = true
    internal_user_database_enabled = false
    
    master_user_options {
      master_user_arn = aws_iam_role.opensearch_master.arn
    }
  }
}

# S3 Buckets
resource "aws_s3_bucket" "storage" {
  bucket = "reposense-storage-${var.environment}"

  tags = {
    Environment = var.environment
  }
}

resource "aws_s3_bucket_versioning" "storage" {
  bucket = aws_s3_bucket.storage.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "storage" {
  bucket = aws_s3_bucket.storage.id

  rule {
    id     = "archive-old-repos"
    status = "Enabled"

    transition {
      days          = 90
      storage_class = "GLACIER"
    }
  }

  rule {
    id     = "delete-old-logs"
    status = "Enabled"

    filter {
      prefix = "logs/"
    }

    expiration {
      days = 30
    }
  }
}
```


### 8.5 Environment Configuration

**Development:**
- EKS: 2 nodes (t3.medium)
- DynamoDB: On-demand pricing
- OpenSearch: Single node (t3.small)
- S3: Standard storage only

**Staging:**
- EKS: 3 nodes (t3.large)
- DynamoDB: On-demand pricing
- OpenSearch: 2 nodes (r6g.large)
- S3: Standard + Intelligent-Tiering

**Production:**
- EKS: 5-20 nodes (t3.large + c5.2xlarge for AI)
- DynamoDB: On-demand with auto-scaling
- OpenSearch: 3 nodes (r6g.xlarge) with Multi-AZ
- S3: Standard + Glacier lifecycle

### 8.6 Deployment Strategy

**Blue-Green Deployment:**
1. Deploy new version to "green" environment
2. Run smoke tests and health checks
3. Gradually shift traffic (10% → 50% → 100%)
4. Monitor error rates and latency
5. Rollback if issues detected
6. Decommission "blue" environment after 24h

**Rollback Procedure:**
```bash
# Rollback to previous version
kubectl rollout undo deployment/ai-service

# Rollback to specific revision
kubectl rollout undo deployment/ai-service --to-revision=3

# Check rollout status
kubectl rollout status deployment/ai-service
```

---

## 9. Security Architecture

### 9.1 Authentication & Authorization

**Authentication Flow:**
1. User initiates GitHub OAuth
2. GitHub redirects with authorization code
3. Backend exchanges code for access token
4. Generate JWT with user claims
5. Return JWT to client
6. Client includes JWT in Authorization header

**JWT Structure:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "githubId": "12345",
  "role": "user",
  "iat": 1707739200,
  "exp": 1707825600
}
```

**Authorization Levels:**
- **Public:** Unauthenticated access to landing page
- **User:** Access to own repositories and chat sessions
- **Admin:** Access to all repositories and analytics


### 9.2 Data Security

**Encryption at Rest:**
- DynamoDB: AWS KMS encryption
- S3: SSE-S3 encryption
- OpenSearch: Encryption enabled
- EBS Volumes: Encrypted with KMS

**Encryption in Transit:**
- TLS 1.3 for all API communication
- Certificate management via AWS ACM
- Internal service mesh with mTLS (Istio)

**Secrets Management:**
- AWS Secrets Manager for API keys
- Kubernetes Secrets for service credentials
- Rotation policy: 90 days
- No secrets in code or environment variables

### 9.3 Network Security

**VPC Configuration:**
```
VPC: 10.0.0.0/16
├── Public Subnets: 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24
│   └── NAT Gateways, Load Balancers
└── Private Subnets: 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24
    └── EKS Nodes, Lambda Functions
```

**Security Groups:**
- ALB: Allow 443 from 0.0.0.0/0
- EKS Nodes: Allow traffic from ALB and within cluster
- OpenSearch: Allow traffic from EKS nodes only
- DynamoDB: VPC endpoint, no internet access

**WAF Rules:**
- Rate limiting: 2000 requests/5min per IP
- SQL injection protection
- XSS protection
- Geographic restrictions (optional)

### 9.4 API Security

**Rate Limiting:**
```javascript
// Per user limits
const RATE_LIMITS = {
  'auth': { requests: 10, window: '1m' },
  'repos': { requests: 100, window: '1m' },
  'ai-chat': { requests: 50, window: '1m' },
  'indexing': { requests: 10, window: '1h' }
};
```

**Input Validation:**
- Request body size limit: 10MB
- Sanitize all user inputs
- Validate GitHub URLs against regex
- Prevent path traversal attacks

**CORS Configuration:**
```javascript
const corsOptions = {
  origin: ['https://reposense.ai', 'https://app.reposense.ai'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  maxAge: 86400
};
```

### 9.5 Compliance & Auditing

**Logging:**
- All API requests logged to CloudWatch
- Authentication events logged separately
- PII data masked in logs
- Log retention: 90 days

**Audit Trail:**
- User actions tracked in DynamoDB
- Repository access logged
- AI query history maintained
- Admin actions require MFA

---

## 10. Scalability & Performance Design

### 10.1 Horizontal Scaling

**Auto-Scaling Configuration:**


**EKS Node Auto-Scaling:**
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: ai-service-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-service
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: ai
      minAllowed:
        cpu: 500m
        memory: 512Mi
      maxAllowed:
        cpu: 4000m
        memory: 4Gi
```

**Lambda Concurrency:**
- Webhook Handler: Reserved concurrency 100
- Async Jobs: Provisioned concurrency 10

**DynamoDB Auto-Scaling:**
- Read capacity: 5-1000 units
- Write capacity: 5-500 units
- Target utilization: 70%

### 10.2 Caching Strategy

**Multi-Layer Caching:**

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: Browser Cache (Static Assets)                      │
│ - Cache-Control: max-age=31536000 for immutable assets     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 2: CloudFront CDN                                      │
│ - TTL: 24h for API responses, 1 year for static assets     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 3: Redis (ElastiCache)                                │
│ - User sessions: TTL 24h                                    │
│ - Repository metadata: TTL 1h                               │
│ - Embeddings cache: TTL 7d                                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 4: Application Cache (In-Memory)                      │
│ - LRU cache for frequent queries                           │
│ - Max size: 1000 entries                                   │
└─────────────────────────────────────────────────────────────┘
```

**Cache Invalidation:**
- Repository update: Invalidate all related caches
- User logout: Invalidate session cache
- Indexing complete: Invalidate repository metadata

### 10.3 Database Optimization

**DynamoDB Best Practices:**
- Use composite keys for efficient queries
- Implement GSI for alternate access patterns
- Batch operations for bulk reads/writes
- Use DynamoDB Streams for change data capture

**OpenSearch Optimization:**
- Index refresh interval: 30s (not real-time)
- Shard size: 10-50GB per shard
- Replica count: 1 for production
- Force merge for read-heavy indices

### 10.4 Performance Targets

**API Response Times:**
- Authentication: < 200ms (p95)
- Repository list: < 300ms (p95)
- AI chat (first token): < 2s (p95)
- AI chat (streaming): < 100ms per token (p95)
- Indexing: < 5min for 1000 files

**Throughput:**
- API Gateway: 10,000 requests/second
- AI Service: 500 concurrent chat sessions
- Indexing Service: 100 repositories/hour

**Availability:**
- SLA: 99.9% uptime
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 5 minutes

---

## 11. Monitoring & Logging Design

### 11.1 CloudWatch Metrics

**Application Metrics:**
```javascript
// Custom metrics published to CloudWatch
const metrics = {
  'AI/ChatLatency': { unit: 'Milliseconds', value: latency },
  'AI/TokensGenerated': { unit: 'Count', value: tokens },
  'Indexing/FilesProcessed': { unit: 'Count', value: fileCount },
  'Indexing/Duration': { unit: 'Seconds', value: duration },
  'API/RequestCount': { unit: 'Count', value: 1 },
  'API/ErrorRate': { unit: 'Percent', value: errorRate }
};
```

**Infrastructure Metrics:**
- EKS: CPU, Memory, Network, Disk I/O
- DynamoDB: Read/Write capacity, Throttles
- OpenSearch: JVM heap, Query latency, Indexing rate
- Lambda: Invocations, Duration, Errors, Throttles


### 11.2 Logging Architecture

**Log Aggregation:**
```
Application Logs → CloudWatch Logs → S3 (Archive)
                         ↓
                  CloudWatch Insights
                         ↓
                  Alarms & Dashboards
```

**Log Levels:**
- ERROR: Application errors, exceptions
- WARN: Degraded performance, retries
- INFO: Important business events
- DEBUG: Detailed diagnostic information (dev only)

**Structured Logging Format:**
```json
{
  "timestamp": "2026-02-12T10:30:00.000Z",
  "level": "INFO",
  "service": "ai-service",
  "traceId": "abc123",
  "userId": "user-uuid",
  "repoId": "repo-uuid",
  "message": "AI query processed",
  "metadata": {
    "latency": 1234,
    "tokens": 500,
    "model": "claude-3.5-sonnet"
  }
}
```

### 11.3 Distributed Tracing

**AWS X-Ray Integration:**
- Trace requests across microservices
- Identify bottlenecks and latency issues
- Visualize service dependencies
- Track error propagation

**Trace Context Propagation:**
```javascript
// Add trace ID to all service calls
const headers = {
  'X-Trace-Id': generateTraceId(),
  'X-Parent-Span-Id': currentSpanId
};
```

### 11.4 Alerting & Notifications

**Critical Alerts (PagerDuty):**
- API error rate > 5%
- AI service down
- Database connection failures
- Indexing service failures

**Warning Alerts (Slack):**
- API latency > 2s (p95)
- High memory usage (> 80%)
- Disk space low (< 20%)
- Unusual traffic patterns

**CloudWatch Alarms:**
```hcl
resource "aws_cloudwatch_metric_alarm" "high_error_rate" {
  alarm_name          = "reposense-high-error-rate"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "5XXError"
  namespace           = "AWS/ApiGateway"
  period              = 300
  statistic           = "Average"
  threshold           = 5
  alarm_description   = "API error rate exceeds 5%"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

### 11.5 Dashboards

**Operations Dashboard:**
- Real-time request rate and latency
- Error rates by service
- Active users and sessions
- Infrastructure health (CPU, memory, disk)

**Business Dashboard:**
- Total repositories indexed
- AI queries per day
- Most popular repositories
- User growth metrics

**AI Performance Dashboard:**
- Average response time
- Token usage and costs
- Model performance metrics
- RAG retrieval accuracy

---

## 12. Future Design Improvements

### 12.1 Short-Term (3-6 months)

**Enhanced AI Capabilities:**
- Multi-repository context for cross-repo queries
- Code generation and refactoring suggestions
- Automated PR review with inline comments
- Support for additional LLM models (GPT-4, Gemini)

**Performance Optimizations:**
- Implement Redis caching layer
- Optimize vector search with HNSW tuning
- Add read replicas for DynamoDB
- Implement GraphQL for flexible queries

**User Experience:**
- Real-time collaboration features
- Code diff visualization in chat
- Saved queries and templates
- Mobile app (React Native)

### 12.2 Medium-Term (6-12 months)

**Advanced Features:**
- Fine-tuned models on user repositories
- Automated documentation generation
- Security vulnerability detection
- Code quality scoring and recommendations

**Scalability:**
- Multi-region deployment for global users
- Implement event sourcing for audit trail
- Add Kafka for event streaming
- Implement CQRS pattern for read/write separation

**Integrations:**
- GitLab and Bitbucket support
- Jira integration for issue tracking
- Slack bot for team collaboration
- VS Code extension

### 12.3 Long-Term (12+ months)

**Enterprise Features:**
- Self-hosted deployment option
- SSO integration (SAML, OIDC)
- Advanced analytics and reporting
- Custom model training on private data
- Team collaboration and sharing

**AI Innovations:**
- Agentic AI for autonomous code improvements
- Multi-modal support (diagrams, screenshots)
- Voice interface for hands-free coding
- Predictive analytics for code health

**Platform Evolution:**
- Marketplace for custom AI agents
- Plugin system for extensibility
- API for third-party integrations
- White-label solution for enterprises

---

## Appendix

### A. Technology Justification

**Why Next.js?**
- Server-side rendering for SEO and performance
- Built-in API routes for BFF pattern
- Excellent developer experience
- Strong TypeScript support

**Why FastAPI for AI Service?**
- Native async support for streaming
- Excellent performance (comparable to Node.js)
- Strong typing with Pydantic
- Rich ecosystem for ML/AI libraries

**Why DynamoDB?**
- Serverless, fully managed
- Predictable performance at scale
- Flexible schema for evolving data models
- Cost-effective for variable workloads

**Why OpenSearch?**
- Native vector search support (k-NN)
- Open-source alternative to Elasticsearch
- AWS managed service
- Strong full-text search capabilities

**Why AWS Bedrock?**
- No infrastructure management
- Pay-per-use pricing
- Access to multiple LLM models
- Built-in security and compliance

### B. Cost Estimation (Monthly)

**Development Environment:**
- EKS: $150
- DynamoDB: $50
- OpenSearch: $100
- S3: $20
- Bedrock: $100
- Total: ~$420/month

**Production Environment (1000 users):**
- EKS: $800
- DynamoDB: $300
- OpenSearch: $600
- S3: $200
- Bedrock: $2000
- CloudFront: $100
- Data Transfer: $200
- Total: ~$4,200/month

### C. Glossary

- **RAG:** Retrieval Augmented Generation
- **LLM:** Large Language Model
- **k-NN:** k-Nearest Neighbors
- **HNSW:** Hierarchical Navigable Small World
- **AST:** Abstract Syntax Tree
- **JWT:** JSON Web Token
- **SSE:** Server-Sent Events
- **CQRS:** Command Query Responsibility Segregation
- **BFF:** Backend for Frontend

---

**Document Version:** 1.0  
**Last Updated:** February 12, 2026  
**Author:** RepoSense AI Engineering Team  
**Status:** Production Ready
