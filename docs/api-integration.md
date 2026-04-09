# API Integration Guide

This guide details the configuration of external services required for the RAG system: NextCloud, Pinecone, and OpenRouter/OpenAI.

## Table of Contents

- [NextCloud Integration](#nextcloud-integration)
- [Pinecone Integration](#pinecone-integration)
- [OpenRouter/OpenAI Integration](#openrouter-openai-integration)
- [Security Best Practices](#security-best-practices)

---

## NextCloud Integration

NextCloud provides centralized document storage with WebDAV API access for the RAG system.

### Instance Setup

#### Self-Hosted Options

**Option 1: Snap Installation (Ubuntu)**
```bash
sudo snap install nextcloud
# Access at http://your-server-ip
```

**Option 2: Docker**
```bash
docker run -d -p 8080:80 nextcloud
```

**Option 3: Manual Installation**

Follow [NextCloud official installation guide](https://docs.nextcloud.com/server/latest/admin_manual/installation/)

#### Managed Providers

| Provider | Starting Price | Features |
|----------|---------------|----------|
| [Hetzner Cloud](https://www.hetzner.com/) | €4/month | EU-based, GDPR compliant |
| [NextCloud Official](https://nextcloud.com/signup/) | €5/month | Official support |
| [OVHcloud](https://www.ovhcloud.com/) | Varies | Multiple datacenter locations |

### Document Organization

Create this folder structure in NextCloud:

```
/Consultations/
└── Raw Data/
    └── Phase 1_White Paper/
        ├── Trade_Union/
        │   ├── document1.pdf
        │   ├── document2.pdf
        │   └── document3.pdf
        └── NGO/ (for future expansion)
```

**Best Practices:**
- Use descriptive filenames
- Maintain consistent naming conventions
- Organize by stakeholder type
- Keep original filenames for traceability

### API Access Configuration

#### 1. Generate App Password

1. Navigate to **Settings** → **Security**
2. Scroll to "Devices & sessions"
3. Under "App passwords":
   - Enter name: `n8n-rag-system`
   - Click "Create new app password"
4. **Copy the password** (shown once only)

#### 2. Construct WebDAV URL

Format:
```
https://your-nextcloud-domain.com/remote.php/dav/files/USERNAME/
```

Examples:
- `https://cloud.example.com/remote.php/dav/files/john/`
- `https://192.168.1.100/remote.php/dav/files/researcher/`

**Test WebDAV Access:**
```bash
curl -u 'username:app-password' \
  'https://your-nextcloud.com/remote.php/dav/files/username/'
```

Should return XML with file list.

### n8n Configuration

In n8n NextCloud nodes:

```javascript
{
  "credentials": {
    "nextCloudApi": {
      "webDavUrl": "https://your-domain.com/remote.php/dav/files/USERNAME/",
      "user": "your-username",
      "password": "your-app-password"
    }
  },
  "parameters": {
    "resource": "folder",
    "operation": "list",
    "path": "/Consultations/Raw Data/Phase 1_White Paper/Trade_Union"
  }
}
```

### Folder Path Configuration

**Current Implementation:**
```
/Consultations/Raw Data/Phase 1_White Paper/Trade_Union
```

**To Customize:**
1. Update path in "List a folder" node
2. Adjust to match your folder structure
3. Ensure path starts with `/`
4. Test with "Execute Node"

---

## Pinecone Integration

Pinecone provides managed vector database infrastructure for semantic search.

### Account Setup

1. Visit [pinecone.io](https://www.pinecone.io/)
2. Click "Start Free"
3. Sign up (email or Google)
4. Verify email address

### Index Creation

#### Via Console

1. Click "Create Index" in Pinecone console
2. Configure:
   ```
   Index Name: euairesearch-archive
   Dimensions: 1536
   Metric: cosine
   Pod Type: p1.x1 (or serverless)
   Region: us-west1-gcp (choose nearest)
   ```
3. Click "Create Index"
4. Wait for status: "Ready" (~30 seconds)

#### Via API (Advanced)

```python
import pinecone

pinecone.init(api_key="your-api-key", environment="us-west1-gcp")

pinecone.create_index(
    name="euairesearch-archive",
    dimension=1536,
    metric="cosine",
    pod_type="p1.x1"
)
```

### Index Configuration

**Dimension: 1536**
- Matches OpenAI text-embedding-ada-002
- **Critical**: Must match embedding model dimensions
- Changing requires re-indexing all vectors

**Metric: Cosine**
- Best for text similarity
- Alternatives: euclidean, dotproduct
- Cosine normalizes vector length (better for embeddings)

**Pod Type:**
- `p1.x1`: Free tier (1 index, 100K vectors)
- `p2.x1`: Production tier (higher performance)
- Serverless: Auto-scaling (pay-per-query)

### Metadata Schema

Each vector includes:

```json
{
  "id": "doc1_page3_chunk1",
  "values": [0.123, -0.456, ...], // 1536 dimensions
  "metadata": {
    "source": "document.pdf",
    "page_number": 3,
    "type": "page_chunk"
  }
}
```

**Metadata Fields:**
- `source`: Filename (used for citations)
- `page_number`: Page number (used for citations)
- `type`: Chunk type (future filtering)

### API Key Management

1. Navigate to "API Keys" in Pinecone console
2. Copy default API key
3. Note environment (e.g., `us-west1-gcp`)

**Security:**
- Treat API key as secret
- Never commit to version control
- Use environment variables
- Rotate keys periodically

### n8n Configuration

In n8n Pinecone nodes:

```javascript
{
  "credentials": {
    "pineconeApi": {
      "apiKey": "your-pinecone-api-key"
    }
  },
  "parameters": {
    "pineconeIndex": "euairesearch-archive",
    "mode": "insert", // or "retrieve-as-tool"
    "topK": 12
  }
}
```

### Monitoring Usage

Check Pinecone console for:
- **Vector Count**: Total vectors stored
- **Query Count**: API requests made
- **Storage Size**: Data volume
- **Performance Metrics**: P50/P99 latency

**Free Tier Limits:**
- 1 index
- 100K vectors
- Standard performance

**Estimating Vectors:**
```
Documents × Pages × Chunks per page = Total vectors
10 docs × 50 pages × 1 chunk = 500 vectors
```

---

## OpenRouter/OpenAI Integration

### OpenRouter (Recommended for Claude Access)

OpenRouter provides unified API access to multiple LLMs, including Claude.

#### Account Setup

1. Visit [openrouter.ai](https://openrouter.ai/)
2. Sign in with Google/GitHub
3. Complete onboarding

#### Add Credits

1. Navigate to "Settings" → "Billing"
2. Add credits (minimum $5)
3. Recommended starting amount: $10

**Pricing (as of 2026):**
- Claude 3.7 Sonnet: ~$3/1M input tokens
- GPT-4 Turbo: ~$10/1M input tokens
- Text embeddings: ~$0.10/1M tokens

**Cost Estimation:**
```
Query Cost = (System Prompt + Retrieved Context + Query) × Price
           = (200 + 6000 + 50) tokens × $3/1M
           = ~$0.02 per query

100 queries = $2
1,000 queries = $20
```

#### Get API Key

1. Navigate to "API Keys"
2. Click "Create API Key"
3. Name: `n8n-rag-system`
4. Copy key (starts with `sk-or-...`)

#### Model Selection

Available models:
- `anthropic/claude-3.7-sonnet:thinking` (recommended)
- `anthropic/claude-3.5-sonnet`
- `openai/gpt-4-turbo`
- `openai/gpt-4o`

**Current Configuration:**
```json
{
  "model": "anthropic/claude-3.7-sonnet:thinking",
  "temperature": 0.1,
  "maxTokens": 1000,
  "topP": 0.1
}
```

#### n8n Configuration

In n8n OpenAI Chat Model node:

```javascript
{
  "credentials": {
    "openAiApi": {
      "apiKey": "sk-or-your-openrouter-key",
      "baseURL": "https://openrouter.ai/api/v1"
    }
  },
  "parameters": {
    "model": "anthropic/claude-3.7-sonnet:thinking",
    "temperature": 0.1,
    "maxTokens": 1000,
    "topP": 0.1
  }
}
```

**Critical**: Set `baseURL` to OpenRouter endpoint

---

### OpenAI Direct (Alternative)

For GPT models only (Claude not available).

#### Setup

1. Visit [platform.openai.com](https://platform.openai.com/)
2. Create account
3. Navigate to "API Keys"
4. Generate new key
5. Add payment method

#### n8n Configuration

```javascript
{
  "credentials": {
    "openAiApi": {
      "apiKey": "sk-your-openai-key"
      // No baseURL needed (uses default)
    }
  },
  "parameters": {
    "model": "gpt-4-turbo",
    "temperature": 0.1,
    "maxTokens": 1000
  }
}
```

### Embeddings Configuration

**Model:** `text-embedding-ada-002`

**Specifications:**
- Dimensions: 1536 (must match Pinecone index)
- Max tokens: 8191
- Cost: ~$0.10/1M tokens

**In n8n Embeddings OpenAI node:**

```javascript
{
  "credentials": {
    "openAiApi": {
      "apiKey": "your-openai-or-openrouter-key",
      "baseURL": "https://openrouter.ai/api/v1" // if using OpenRouter
    }
  },
  "parameters": {
    "batchSize": 200
  }
}
```

**Batch Size:**
- Higher = faster ingestion
- Lower = more stable (less API errors)
- Recommended: 200

---

## Security Best Practices

### API Key Storage

**DO:**
- ✅ Store in n8n credential manager (encrypted)
- ✅ Use environment variables for local dev
- ✅ Rotate keys every 90 days
- ✅ Use separate keys for dev/prod

**DON'T:**
- ❌ Commit keys to Git
- ❌ Share keys in chat/email
- ❌ Use same key across multiple services
- ❌ Hardcode in workflow JSON

### Access Control

**NextCloud:**
- Use app-specific passwords (not main password)
- Set folder permissions (read-only for n8n if possible)
- Enable 2FA for admin account
- Monitor access logs

**Pinecone:**
- Use restricted API keys (if available)
- Monitor query patterns for anomalies
- Set up usage alerts
- Enable IP allowlisting if possible

**OpenRouter/OpenAI:**
- Set spending limits
- Enable usage alerts
- Monitor for unusual activity
- Use separate keys per application

### Data Privacy

**Considerations:**

| Service | Data Location | Privacy Notes |
|---------|---------------|---------------|
| NextCloud | Self-hosted/EU | ✅ Full control possible |
| Pinecone | US (various regions) | ⚠️ Review DPA |
| OpenRouter | US | ⚠️ Data sent to LLM providers |
| Anthropic (Claude) | US | ⚠️ Check terms of service |

**For Sensitive Data:**
1. Self-host NextCloud in compliant region
2. Review Pinecone data processing agreement
3. Check GDPR compliance for LLM providers
4. Consider on-premise LLM alternatives

### Webhook Security

**Chat Interface Protection:**

1. **Enable Authentication:**
   ```javascript
   {
     "public": false,
     "authentication": "header",
     "authHeader": "Authorization: Bearer secret-token"
   }
   ```

2. **Use HTTPS Only:**
   - Ensure n8n has SSL certificate
   - Never expose HTTP webhooks publicly

3. **Rate Limiting:**
   - Add rate limit node before chat trigger
   - Prevent abuse (e.g., max 10 queries/minute per IP)

4. **IP Allowlisting:**
   - Restrict to known IP ranges (if possible)
   - Use VPN for remote access

### Environment Variables

Create `.env` file (never commit):

```bash
# NextCloud
NEXTCLOUD_URL=https://cloud.example.com
NEXTCLOUD_USER=researcher
NEXTCLOUD_APP_PASSWORD=xxxxx

# Pinecone
PINECONE_API_KEY=xxxxx
PINECONE_ENVIRONMENT=us-west1-gcp
PINECONE_INDEX=euairesearch-archive

# OpenRouter
OPENROUTER_API_KEY=sk-or-xxxxx

# OpenAI (if using direct)
OPENAI_API_KEY=sk-xxxxx
```

**Load in n8n:**
```bash
docker run -d \
  --env-file .env \
  -p 5678:5678 \
  n8nio/n8n
```

---

## Troubleshooting API Issues

### NextCloud: 401 Unauthorized

**Check:**
- WebDAV URL format (includes `/remote.php/dav/files/USERNAME/`)
- Username case (case-sensitive)
- App password (not main password)
- Account has access to folder

**Test:**
```bash
curl -v -u 'user:password' 'https://cloud.example.com/remote.php/dav/files/user/'
```

### Pinecone: Index Not Found

**Check:**
- Index name spelling (case-sensitive)
- Index status (must be "Ready")
- API key has access to index
- Environment matches (e.g., `us-west1-gcp`)

### OpenRouter: Model Not Available

**Check:**
- Credits balance (must have funds)
- Model name spelling
- Base URL set correctly (`https://openrouter.ai/api/v1`)
- API key valid

**Test:**
```bash
curl https://openrouter.ai/api/v1/models \
  -H "Authorization: Bearer $OPENROUTER_API_KEY"
```

---

## Summary

This guide covered:

✅ NextCloud setup and WebDAV configuration  
✅ Pinecone index creation and metadata schema  
✅ OpenRouter/OpenAI API access  
✅ Security best practices  
✅ Troubleshooting common API issues

**Next Steps:**
- Complete [Setup Guide](setup-guide.md) for full workflow configuration
- Review [Usage Examples](usage-examples.md) for query patterns

**Important Reminders:**
- Keep API keys secret
- Monitor usage and costs
- Test configurations before production
- Document any customizations
