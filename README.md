# EU AI Act RAG System

AI-powered research assistant for analyzing EU AI Act consultation responses using Retrieval-Augmented Generation (RAG).

![n8n](https://img.shields.io/badge/n8n-workflow-blue?logo=n8n)
![Pinecone](https://img.shields.io/badge/Pinecone-vector%20database-green)
![Claude](https://img.shields.io/badge/Claude-3.7%20Sonnet-purple)
![OpenAI](https://img.shields.io/badge/OpenAI-embeddings-orange)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## Overview

This RAG system provides an interactive, AI-powered interface for querying EU AI Act White Paper consultation documents. Built with n8n workflow automation, it combines semantic search with Claude 3.7 Sonnet's advanced reasoning capabilities to deliver academic-grade responses with precise source citations.

**Key Capabilities:**
- Ask questions about Trade Union consultation responses in natural language
- Extract verbatim quotes with page-level citations
- Perform thematic analysis across multiple documents
- Receive structured, academic-grade responses with no hallucination

![Chat Interface](screenshots/chat-interface-initial.png)

## Features

### ✨ Core Capabilities

- **Verbatim Quote Extraction**: Extracts quotes exactly as they appear in source documents
- **Page-Level Citations**: Every claim includes precise source and page number
- **Semantic Search**: Vector similarity search across 10+ research documents
- **Thematic Analysis**: Groups evidence from multiple documents by theme
- **Conversational Memory**: Maintains context across 10 previous messages
- **Academic Integrity**: Refuses to answer when information isn't available rather than hallucinating

### 🔍 Search & Retrieval

- **Top-K Retrieval**: Fetches 12 most relevant document chunks per query
- **Metadata Preservation**: Tracks source filename and page number for each chunk
- **Multi-Document Synthesis**: Combines information across different consultation responses
- **Keyword Enhancement**: Enriches chunks with AI-extracted keywords for better retrieval

## System Architecture

The system operates on two distinct pipelines:

### Data Ingestion Pipeline

```
NextCloud Storage → List Folder → Filter PDFs → Download Files →
Extract Text → JavaScript Processing → AI Keyword Extraction →
Generate Embeddings → Pinecone Vector Store
```

### Query Pipeline

```
User Query → Chat Trigger → AI Agent →
[ResearchSearch Tool → Pinecone Top-K=12 Retrieval] →
Claude 3.7 Sonnet (temp=0.1) + Buffer Memory →
Response with Citations
```

![Workflow Architecture](screenshots/workflow-architecture.png)

**Read more**: [System Architecture Documentation](docs/architecture.md)

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Workflow Automation** | n8n | Orchestrates data ingestion and query processing |
| **Vector Database** | Pinecone | Stores and retrieves document embeddings |
| **Embeddings** | OpenAI text-embedding-ada-002 | Converts text to 1536-dimensional vectors |
| **LLM** | Claude 3.7 Sonnet (via OpenRouter) | Generates responses with extended reasoning |
| **Document Storage** | NextCloud | Hosts source PDF documents |
| **Framework** | LangChain (n8n nodes) | Provides RAG infrastructure |

**Configuration:**
- Temperature: 0.1 (focused, deterministic responses)
- Top-K: 12 chunks
- Max Tokens: 1000
- Memory Window: 10 messages
- Embedding Dimensions: 1536

## Quick Start

### Prerequisites

- n8n instance (self-hosted or cloud)
- NextCloud instance with consultation documents
- Pinecone account (free tier available)
- OpenRouter API key (for Claude access)

### Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/spunfromsun/eu-ai-act-rag.git
   cd eu-ai-act-rag
   ```

2. **Import workflow to n8n**
   - Download `workflows/n8n-workflow.json`
   - In n8n: **Workflows** → **Import from File**
   - Select the JSON file

3. **Configure credentials**
   - Create NextCloud API credential
   - Create Pinecone API credential
   - Create OpenAI/OpenRouter API credential
   - Update credential IDs in workflow nodes

4. **Adjust configuration**
   - Update NextCloud folder path
   - Set Pinecone index name
   - Customize system prompt (optional)

5. **Test the workflow**
   - Run data ingestion: Click "Execute workflow"
   - Enable workflow for chat interface
   - Send test query via webhook URL

**Detailed Setup Guide**: [docs/setup-guide.md](docs/setup-guide.md)

## Screenshots

### Chat Interface - Initial State
![Chat Initial](screenshots/chat-interface-initial.png)

### Example Query - AI Risk Analysis
![Query Example](screenshots/query-example-ai-risk.png)

*Query: "Point me to the main documents focusing on 'AI risk'. First, list the documents that mention 'AI Risk'. Are there any adjacent themes that are also mentioned repeatedly with 'AI risk'? Second, pull any verbatims that mention 'AI Risk'. Reply ONLY if you can cite exact page/doc."*

**Response includes:**
- Document identification with sources
- Adjacent themes (Deepfakes, Self-learning applications, Bias and discrimination)
- Structured formatting with bullet points
- Academic tone with precise citations

### Workflow Architecture
![Workflow](screenshots/workflow-architecture.png)

*Complete n8n workflow showing data ingestion (top) and query pipelines (bottom)*

## Documentation

- **[System Architecture](docs/architecture.md)** - Detailed component breakdown, system prompt, design decisions
- **[Setup Guide](docs/setup-guide.md)** - Step-by-step deployment instructions (self-hosted & n8n Cloud)
- **[API Integration](docs/api-integration.md)** - NextCloud, Pinecone, OpenRouter configuration
- **[Usage Examples](docs/usage-examples.md)** - Query patterns, best practices, limitations

## Usage Examples

### Basic Document Search
```
User: "Which documents mention 'transparency'?"

AI: Lists all documents discussing transparency with source citations
```

### Thematic Analysis
```
User: "What are the main concerns about biometric identification?"

AI: Provides structured analysis grouped by theme with multi-document evidence
```

### Verbatim Quote Extraction
```
User: "Find all verbatim quotes mentioning 'fundamental rights'"

AI: Extracts exact quotes with (Source: filename.pdf, Page: X) format
```

**More examples**: [docs/usage-examples.md](docs/usage-examples.md)

## Related Projects

### 📊 EU AI Act Consultation Analysis

This RAG system queries consultation documents analyzed in the **[EU AI Act Consultation Analysis](https://github.com/spunfromsun/eu-ai-act-consultation-analysis)** project, which features:

- Machine learning analysis (BERTopic topic modeling)
- Interactive data visualizations (Plotly choropleth maps, radar charts, stacked bar charts)
- Comparative analysis of NGO vs Trade Union perspectives
- Statistical analysis of 32+ Likert scale questions
- 2,500+ lines of Python data science code

**[→ View the Analysis Project](https://github.com/spunfromsun/eu-ai-act-consultation-analysis)**

### 🔧 Data Collection Toolkit

Documents are collected using the **[haveyoursay-analysis](https://github.com/spunfromsun/haveyoursay-analysis)** toolkit:

- Fetch EU "Have Your Say" consultation data via API
- Download attachments with retry logic
- Export structured CSV files for analysis
- Docker support for reproducible workflows

## System Prompt

The AI Agent uses a carefully designed system prompt to ensure academic rigor:

```
Role: You are an expert qualitative research assistant. You have access to a database of 10 research documents.

Goal: Answer the researcher's query using only the retrieved context.

Strict Rules for Response:
1. Verbatim Quotes: Extract quotes exactly as they appear. Do not paraphrase.
2. Citations: Every claim MUST be followed by (Source: [Filename], Page: [Number]).
3. Thematic Analysis: Group evidence from multiple documents.
4. Honesty: If context doesn't contain the answer, say "I cannot find information about that" rather than hallucinating.

Tone: Academic, precise, and objective.
Formatting: Use bolding and bullet points for readability.
```

**Full technical details**: [docs/architecture.md](docs/architecture.md)

## Configuration

### Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
# Credential IDs (from n8n)
NEXTCLOUD_CREDENTIAL_ID=your-id
OPENAI_CREDENTIAL_ID=your-id
PINECONE_CREDENTIAL_ID=your-id

# NextCloud
NEXTCLOUD_URL=https://your-instance.com
NEXTCLOUD_DOCUMENT_PATH=/Consultations/Raw Data/Phase 1_White Paper/Trade_Union

# Pinecone
PINECONE_INDEX=euairesearch-archive

# Model Configuration
LLM_MODEL=anthropic/claude-3.7-sonnet:thinking
TEMPERATURE=0.1
TOP_K=12
```

### Customization

**Adjust system prompt**: Edit the AI Agent node's `systemMessage` parameter

**Change retrieval count**: Modify `topK` in ResearchSearch node (default: 12)

**Update temperature**: Adjust in OpenAI Chat Model node (0.1 = focused, 1.0 = creative)

**Add more documents**: Upload PDFs to NextCloud folder and re-run ingestion

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

**Areas for contribution:**
- Support for additional document formats (Word, HTML)
- Multi-language support
- Enhanced metadata extraction
- Alternative LLM integrations
- Improved chunking strategies

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **n8n**: Workflow automation platform
- **Pinecone**: Vector database infrastructure
- **Anthropic**: Claude 3.7 Sonnet LLM
- **OpenAI**: text-embedding-ada-002 embeddings
- **European Commission**: Source consultation data

## Contact

**Author**: Suneet Puri

**Related Work**:
- [EU AI Act Analysis Repository](https://github.com/spunfromsun/eu-ai-act-consultation-analysis)
- [Have Your Say Analysis Toolkit](https://github.com/spunfromsun/haveyoursay-analysis)
- [Self-Hosting n8n Guide](https://spunfromsun.hashnode.dev/self-hosting-n8n-for-local-business-solving-the-activation-failed-loop-on-hostinger-vps)

For questions or collaboration opportunities, please open an issue or submit a pull request.

---

**Built with**: n8n, Pinecone, Claude 3.7 Sonnet, OpenAI Embeddings, NextCloud
