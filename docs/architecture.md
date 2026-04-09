# System Architecture

This document provides a detailed technical breakdown of the EU AI Act RAG system, including data flows, component interactions, and design decisions.

## Table of Contents

- [Overview](#overview)
- [Data Flow Diagrams](#data-flow-diagrams)
- [Components Deep Dive](#components-deep-dive)
- [System Prompt](#system-prompt)
- [Design Decisions](#design-decisions)
- [Metadata Structure](#metadata-structure)

---

## Overview

The RAG system operates on a **dual-pipeline architecture**:

1. **Data Ingestion Pipeline**: Processes PDF documents from NextCloud, extracts text, generates embeddings, and stores vectors in Pinecone
2. **Query Pipeline**: Receives user queries, retrieves relevant document chunks, and generates responses using Claude 3.7 Sonnet

This separation ensures:
- **Scalability**: Ingestion can run independently of queries
- **Flexibility**: Documents can be re-processed without affecting live queries
- **Performance**: Query pipeline optimized for low-latency responses

---

## Data Flow Diagrams

### Data Ingestion Pipeline

```
┌──────────────────┐
│ NextCloud Storage│
│  (PDF Documents) │
└────────┬─────────┘
         │
         ▼
┌────────────────────┐
│   List Folder      │
│ /Consultations/... │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Filter (.pdf)     │
│  Only PDF files    │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Download Files    │
│  Binary data       │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Extract from File  │
│  PDF → Text        │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Code (JavaScript)  │
│  - Split by page   │
│  - Add metadata    │
│  - Create chunks   │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Message a model    │
│  Keyword extract   │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│   Edit Fields      │
│  Enrich with KWs   │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Generate Embeddings│
│  OpenAI Ada-002    │
│  (1536 dimensions) │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Pinecone Storage   │
│  Vector + Metadata │
└────────────────────┘
```

**Key Steps:**

1. **List Folder**: Scans NextCloud directory for files
2. **Filter**: Only processes `.pdf` files
3. **Download**: Retrieves file binary data
4. **Extract**: PDF-to-text extraction (preserves page structure)
5. **JavaScript Processing**: 
   - Splits text by estimated page count
   - Adds 200-character overlap to prevent sentence splitting
   - Prepends source stamp with filename and page number
   - Creates metadata object
6. **Keyword Extraction**: GPT-4o-mini extracts top 10 themes/entities
7. **Edit Fields**: Appends keywords to chunk text
8. **Embeddings**: OpenAI text-embedding-ada-002 converts to vectors
9. **Storage**: Pinecone stores vectors with metadata

**Limit**: Processes 10 documents per execution (configurable)

---

### Query Pipeline

```
┌────────────────────┐
│   User Query       │
│  "What are main    │
│   concerns about   │
│   AI risk?"        │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Chat Trigger      │
│  (Webhook)         │
└────────┬───────────┘
         │
         ▼
┌────────────────────────────────────────────┐
│              AI Agent                      │
│  ┌──────────────────────────────────────┐ │
│  │  1. Receives query                   │ │
│  │  2. Calls ResearchSearch tool        │ │
│  │  3. Receives Top-12 chunks           │ │
│  │  4. Constructs prompt with context   │ │
│  │  5. Sends to LLM                     │ │
│  │  6. Returns formatted response       │ │
│  └──────────────────────────────────────┘ │
└───┬────────────────────────────────────┬───┘
    │                                    │
    │ ┌──────────────────────┐          │
    │ │  ResearchSearch Tool │          │
    │ │  (Pinecone Retrieval)│          │
    │ │  • Embeds query      │          │
    │ │  • Vector search     │          │
    │ │  • Returns Top-12    │          │
    │ └──────────────────────┘          │
    │                                    │
    ▼                                    ▼
┌──────────────┐              ┌─────────────────┐
│ Claude 3.7   │              │  Simple Memory  │
│   Sonnet     │◄─────────────│  (10 messages)  │
│ (Thinking)   │              │                 │
│ • Temp: 0.1  │              └─────────────────┘
│ • Max: 1000  │
│ • Top-P: 0.1 │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  Response with   │
│   Citations      │
│ (Source: ...,    │
│  Page: ...)      │
└──────────────────┘
```

**Key Steps:**

1. **Chat Trigger**: Receives user query via webhook
2. **AI Agent**: Orchestrates the RAG process
3. **ResearchSearch Tool**: 
   - Embeds query using same model (Ada-002)
   - Performs cosine similarity search in Pinecone
   - Returns Top-12 most relevant chunks
4. **Claude 3.7 Sonnet**:
   - Receives system prompt + retrieved chunks + query
   - Uses extended thinking mode for reasoning
   - Generates response with citations
5. **Simple Memory**: Maintains last 10 messages for context
6. **Response**: Formatted with citations, returned to user

---

## Components Deep Dive

### Data Ingestion Components

#### 1. NextCloud Integration

**Purpose**: Centralized document storage with API access

**Configuration:**
```javascript
{
  "path": "/Consultations/Raw Data/Phase 1_White Paper/Trade_Union",
  "operation": "list" | "download"
}
```

**Why NextCloud?**
- Self-hosted option for data sovereignty
- WebDAV API for programmatic access
- Folder structure for organization
- Version control for documents

#### 2. PDF Text Extraction

**Node**: Extract from File

**Capabilities:**
- Page-aware extraction (preserves page count)
- Binary data handling
- Text encoding management

**Limitations:**
- OCR not included (assumes text-based PDFs)
- Complex layouts may affect extraction quality

#### 3. JavaScript Processing

**Purpose**: Custom chunking logic with metadata enrichment

**Algorithm:**
```javascript
const textPerPage = Math.ceil(text.length / numPages);
const overlap = 200; // characters

for (let i = 0; i < numPages; i++) {
  const start = i * textPerPage;
  const end = Math.min((i + 1) * textPerPage + overlap, text.length);
  
  let pageText = text.slice(start, end).replace(/\s+/g, ' ').trim();
  
  // Prepend source stamp
  const stampedText = `
--------------------------------------------------
DOCUMENT: ${filename}
APPROXIMATE PAGE: ${i + 1}
--------------------------------------------------
${pageText}`;
}
```

**Key Features:**
- **Mathematical page splitting**: Estimates page boundaries based on character count
- **Overlap**: 200-character overlap prevents sentence fragmentation
- **Source stamping**: Prepends metadata so LLM sees it first
- **Metadata object**: Separate structured metadata for Pinecone filtering

**Trade-offs:**
- Page numbers are approximate (not exact PDF page numbers)
- Overlap creates slight redundancy (improves recall)

#### 4. Keyword Enhancement (Optional)

**Node**: Message a model (GPT-4o-mini)

**Prompt**: 
```
You are a keyword extractor. Output ONLY a comma-separated list of the top 10 themes and entities in the text.
```

**Purpose**: Enriches chunks with semantic keywords for better retrieval

**Example Output**:
```
AI regulation, risk assessment, fundamental rights, transparency, biometric identification, self-learning systems, legal certainty, EU values, accountability, trade unions
```

**Why GPT-4o-mini?**
- Fast (low latency)
- Cost-effective
- Sufficient for keyword extraction task

#### 5. Embeddings

**Model**: OpenAI text-embedding-ada-002

**Specifications:**
- **Dimensions**: 1536
- **Max tokens**: 8191
- **Cost**: ~$0.0001 per 1K tokens
- **Metric**: Cosine similarity

**Batch Size**: 200 (configurable)

**Why Ada-002?**
- Industry standard for RAG applications
- Balanced performance/cost
- Wide compatibility with vector databases

#### 6. Pinecone Vector Storage

**Index Configuration:**
```javascript
{
  "name": "euairesearch-archive",
  "dimensions": 1536,
  "metric": "cosine",
  "mode": "insert"
}
```

**Metadata Structure**:
```json
{
  "source": "F529966-CONSULTATION_LIVRE_BLANC...pdf",
  "page_number": 3,
  "type": "page_chunk"
}
```

**Storage Capacity**:
- Free tier: 100K vectors
- ~10 documents × 50 pages × 1 chunk/page = 500 vectors
- Sufficient for 1,000+ page corpus

---

### Query Components

#### 1. Chat Trigger

**Type**: Webhook-based chat interface

**Configuration:**
```javascript
{
  "public": true,
  "initialMessages": "Hi Gwen, \nHow can I help?",
  "title": "EU AI Act White Paper Consultations Research Assistant",
  "subtitle": "Ask me anything about the Phase 1 Trade Union Attachments",
  "inputPlaceholder": "Type your question here:"
}
```

**Security**: 
- Webhook ID required for access
- Can be made private (authentication required)

#### 2. AI Agent

**Type**: LangChain ReAct Agent

**Purpose**: Orchestrates tool calling and response generation

**Flow:**
1. Receives user query
2. Determines if ResearchSearch tool is needed
3. Calls tool with query
4. Receives chunks
5. Constructs final prompt: `[System Prompt] + [Retrieved Context] + [User Query]`
6. Sends to LLM
7. Returns formatted response

**Why ReAct Agent?**
- Supports tool calling
- Maintains conversation flow
- Integrates with LangChain ecosystem

#### 3. ResearchSearch Tool

**Type**: Pinecone Vector Store (Retrieve Mode)

**Configuration:**
```javascript
{
  "mode": "retrieve-as-tool",
  "toolDescription": "Use this tool to search through the research PDFs regarding the EU AI act white paper consultation responses. It contains page-level text from consultation responses. Use the 'source' and 'page_number' in the metadata for citations.",
  "topK": 12
}
```

**Retrieval Process:**
1. Embed user query (Ada-002)
2. Cosine similarity search in Pinecone
3. Return Top-12 chunks sorted by score
4. Include metadata (source, page_number)

**Top-K = 12 Rationale:**
- Balances context breadth vs. token efficiency
- ~12 chunks × 500 tokens/chunk = 6,000 tokens
- Allows multi-document synthesis
- Leaves room for system prompt + conversation history

#### 4. Claude 3.7 Sonnet

**Model**: `anthropic/claude-3.7-sonnet:thinking` (via OpenRouter)

**Configuration:**
```javascript
{
  "temperature": 0.1,
  "maxTokens": 1000,
  "topP": 0.1
}
```

**Why Claude 3.7 Sonnet?**
- **Extended thinking mode**: Better reasoning for complex queries
- **Instruction following**: Adheres to strict citation rules
- **Academic writing**: Natural tone for research context
- **Lower hallucination**: Refuses to answer when uncertain

**Temperature 0.1**:
- Deterministic responses
- Focused on retrieved context
- Minimal creative interpretation
- Essential for academic accuracy

**Max Tokens 1000**:
- Sufficient for structured responses
- Forces conciseness
- Reduces cost per query

**Top-P 0.1**:
- Narrow sampling (high confidence tokens only)
- Reduces variability
- Complements low temperature

#### 5. Simple Memory

**Type**: Buffer Window Memory

**Configuration:**
```javascript
{
  "contextWindowLength": 10
}
```

**Purpose**: Maintains conversation context

**Storage**: Last 10 messages (user + assistant)

**Use Cases:**
- Follow-up questions ("Tell me more about that document")
- Clarifications ("What was the page number again?")
- Multi-turn analysis

**Limitations:**
- No semantic compression (full messages stored)
- Older messages dropped after 10 turns

---

## System Prompt

The AI Agent uses this carefully designed system prompt to ensure academic rigor:

```
Role: You are an expert qualitative research assistant. You have access to a database of 10 research documents.

Goal: Answer the researcher's query using only the retrieved context.

Strict Rules for Response:

    Verbatim Quotes: When the user asks for quotes, you must extract them exactly as they appear in the text. Do not paraphrase quotes.

    Citations: Every single claim or quote MUST be immediately followed by a citation in this format: (Source: [Filename], Page: [Number]).

    Thematic Analysis: If asked for themes, group evidence from multiple documents.

    Honesty: If the retrieved context does not contain the answer, say "I cannot find information about that in the provided documents" rather than hallucinating.

Tone: Academic, precise, and objective.
    Formatting: Use bolding and bullet points to make your research summaries easy to read.
```

### Prompt Design Rationale

**"Expert qualitative research assistant"**:
- Sets expectation for academic rigor
- Frames role as supportive (assistant, not authority)

**"Using only the retrieved context"**:
- Explicit grounding instruction
- Prevents knowledge base contamination

**"Verbatim Quotes"**:
- Critical for research integrity
- Prevents paraphrasing errors

**Citation Format**:
- Standardized format ensures consistency
- Filename + Page makes verification easy

**"Honesty" Rule**:
- Explicitly counters hallucination tendency
- Provides fallback phrase

**Tone Specification**:
- "Academic" → formal, structured
- "Precise" → specific, not vague
- "Objective" → neutral, no opinions

**Formatting Guidance**:
- "Bolding" → highlights key points
- "Bullet points" → improves readability

---

## Design Decisions

### Why Pinecone?

**Alternatives Considered:**
- **FAISS** (local): No managed infrastructure, requires hosting
- **Weaviate** (self-hosted): Complex setup, maintenance overhead
- **Qdrant** (self-hosted): Good but requires separate service

**Pinecone Advantages:**
- ✅ Managed service (no infrastructure)
- ✅ Free tier for prototyping
- ✅ Fast retrieval at scale
- ✅ Native n8n integration
- ✅ Metadata filtering support

**Trade-off**: Vendor lock-in, API dependency

---

### Why Claude 3.7 Sonnet (not GPT-4)?

**Comparison:**

| Feature | Claude 3.7 Sonnet | GPT-4 Turbo |
|---------|-------------------|-------------|
| Reasoning | Extended thinking mode | Standard reasoning |
| Instruction following | Excellent | Very good |
| Hallucination rate | Lower | Moderate |
| Citation accuracy | High (follows format strictly) | Good |
| Cost (via OpenRouter) | ~$3/1M input tokens | ~$10/1M input tokens |
| Context window | 200K tokens | 128K tokens |

**Decision**: Claude 3.7 Sonnet for better instruction following and lower hallucination

---

### Why Top-K = 12?

**Tested Values:**

- **K=5**: Too narrow, missed relevant context
- **K=8**: Better, but insufficient for multi-doc queries
- **K=12**: ✅ Sweet spot (broad coverage, manageable tokens)
- **K=20**: Diminishing returns, too many irrelevant chunks

**Token Budget:**
```
System Prompt: ~200 tokens
Retrieved Chunks: 12 × 500 = 6,000 tokens
Conversation Memory: 10 × 100 = 1,000 tokens
User Query: ~50 tokens
TOTAL INPUT: ~7,250 tokens

Max Tokens Output: 1,000 tokens
TOTAL: ~8,250 tokens (well within 200K context window)
```

---

### Why 200-Character Overlap?

**Problem**: Mathematical page splitting can cut sentences mid-word

**Solution**: Add overlap between chunks

**Overlap Size Rationale:**
- Average sentence: 15-25 words
- Average word: 5 characters
- Average sentence: ~100 characters
- **200 characters** ≈ 2 sentences of safety margin

**Trade-off**: Slight redundancy (improves recall, minimal cost impact)

---

## Metadata Structure

### Chunk Metadata

Each vector in Pinecone includes:

```json
{
  "source": "F529966-CONSULTATION_LIVRE_BLANC_EUROPEEN_29_Mai_consolid__avec_groupe_IA_CFDT_Cadres.pdf",
  "page_number": 3,
  "type": "page_chunk"
}
```

**Usage:**
- `source`: Used for (Source: ...) citations
- `page_number`: Used for (Page: ...) citations
- `type`: Reserved for future filtering (e.g., "summary" vs. "page_chunk")

### Source Stamp

Prepended to chunk text (visible to LLM):

```
--------------------------------------------------
DOCUMENT: F529966-CONSULTATION_LIVRE_BLANC...pdf
APPROXIMATE PAGE: 3
--------------------------------------------------
[Actual text content here...]
```

**Why Both?**
- **Metadata**: Structured data for Pinecone filtering
- **Source Stamp**: Ensures LLM sees source context immediately

---

## Performance Considerations

### Ingestion Speed

**Bottlenecks:**
1. PDF download from NextCloud (~1-2s per file)
2. OpenAI embedding API (~2s per batch of 200 chunks)

**Optimization:**
- Batch embeddings (200 per request)
- Limit concurrent downloads (10 per run)

**Estimated Time:**
- 10 documents × 50 pages = 500 chunks
- 500 chunks / 200 batch = 3 API calls
- 3 calls × 2s = 6 seconds (embedding)
- Plus download time: ~10-15 seconds total

### Query Speed

**Latency Breakdown:**
1. Pinecone vector search: ~100-200ms
2. Claude 3.7 Sonnet inference: ~2-4s
3. Total: ~3-5 seconds per query

**User Experience**: Acceptable for research assistant use case

---

## Scalability

### Current Limits

- **Documents**: 10 per ingestion run (configurable)
- **Vectors**: 100K (Pinecone free tier)
- **Corpus Size**: ~1,000 pages (500-1,000 vectors)

### Scaling Up

**For 100+ documents:**
1. Upgrade Pinecone to paid tier (unlimited vectors)
2. Remove Limit node or increase maxItems
3. Consider batch processing (separate workflows per doc set)

**For Multi-Language:**
1. Use multilingual embedding model (e.g., `multilingual-e5-large`)
2. Update Pinecone index dimensions
3. Adjust system prompt for language handling

**For Real-Time Updates:**
1. Add file watcher trigger (instead of manual)
2. Incremental ingestion (only new/updated files)
3. Vector deduplication logic

---

## Security Considerations

### Data Privacy

- **Document Storage**: Self-hosted NextCloud (data sovereignty)
- **Vector Storage**: Pinecone (US-based, check DPA)
- **LLM Processing**: OpenRouter/Anthropic (check terms)

**Recommendation**: Review data residency requirements for sensitive documents

### API Key Management

- **n8n Credentials**: Encrypted at rest
- **Environment Variables**: Use for local development
- **Webhook Authentication**: Enable for production

### Access Control

- **NextCloud**: Folder permissions
- **Chat Interface**: Webhook ID (obscurity-based security)
- **Recommendation**: Add authentication layer for production

---

## Future Enhancements

### Potential Improvements

1. **Hybrid Search**: Combine vector similarity with keyword search (BM25)
2. **Re-ranking**: Add cross-encoder model to re-rank Top-12 results
3. **Multi-Vector Embeddings**: Store document-level + chunk-level vectors
4. **Query Expansion**: Use LLM to generate query variations
5. **Citation Verification**: Post-process to verify citations against source
6. **Structured Metadata**: Extract organization name, date, document type
7. **Analytics Dashboard**: Track query patterns, popular topics

### Architecture Evolution

**Microservices Split:**
- Ingestion service (scheduled)
- Query service (always-on)
- Admin interface (workflow management)

**Database Addition:**
- PostgreSQL for structured metadata
- Full-text search index (complement vector search)

---

## Troubleshooting

### Common Issues

**Ingestion fails:**
- Check NextCloud folder path
- Verify credentials
- Check PDF file integrity

**No results returned:**
- Verify Pinecone index has vectors
- Check embedding model consistency
- Test with simple queries first

**Citations missing:**
- Review system prompt configuration
- Check metadata preservation in JavaScript node
- Verify source stamp prepending

**Irrelevant results:**
- Adjust Top-K value
- Review chunking strategy
- Consider query expansion

---

## Conclusion

This architecture balances **simplicity** (manageable with n8n), **accuracy** (strict citation rules), and **performance** (sub-5-second queries). The dual-pipeline design allows independent scaling of ingestion and retrieval, while the LangChain agent framework provides flexibility for future enhancements.

**Key Strengths:**
- ✅ No-code workflow (accessible to non-developers)
- ✅ Production-grade LLM (Claude 3.7 Sonnet)
- ✅ Managed infrastructure (Pinecone, OpenRouter)
- ✅ Academic rigor (citation enforcement)

**Trade-offs:**
- Vendor dependencies (Pinecone, OpenRouter)
- Approximate page numbers (not exact PDF pages)
- Limited to text-based PDFs (no OCR)

For most research assistant use cases, these trade-offs are acceptable given the significant reduction in implementation complexity.
