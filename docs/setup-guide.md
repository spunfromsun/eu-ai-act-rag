# Setup Guide

This guide provides step-by-step instructions for deploying the EU AI Act RAG system, from setting up n8n to configuring all external services.

## Table of Contents

- [Prerequisites](#prerequisites)
- [n8n Deployment Options](#n8n-deployment-options)
- [Setup External Services](#setup-external-services)
- [Import Workflow to n8n](#import-workflow-to-n8n)
- [Configure Credentials](#configure-credentials)
- [Configure Node Parameters](#configure-node-parameters)
- [Test the Pipeline](#test-the-pipeline)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, ensure you have:

- [ ] **n8n instance** (self-hosted or cloud)
- [ ] **NextCloud instance** (self-hosted or managed)
- [ ] **Pinecone account** (free tier available)
- [ ] **OpenRouter API key** (for Claude 3.7 Sonnet access)
- [ ] **Basic understanding** of workflow automation concepts

**Estimated Setup Time**: 30-60 minutes (depending on n8n deployment method)

---

## n8n Deployment Options

Choose one of the following deployment methods:

### Option 1: Self-Hosted n8n on Hostinger VPS (Recommended for Privacy)

Follow this comprehensive guide by the repository author:

📘 **[Self-Hosting n8n for Local Business: Solving the "Activation Failed" Loop on Hostinger VPS](https://spunfromsun.hashnode.dev/self-hosting-n8n-for-local-business-solving-the-activation-failed-loop-on-hostinger-vps)**

This guide covers:
- ✅ Hostinger VPS provisioning
- ✅ Docker-based n8n installation
- ✅ SSL certificate setup with Let's Encrypt
- ✅ Troubleshooting activation issues
- ✅ Production deployment best practices
- ✅ Environment variable configuration

**Why Self-Hosted?**
- Full control over data
- No vendor lock-in
- Custom domain support
- Cost-effective for heavy usage

**Requirements:**
- VPS with 2GB+ RAM
- Ubuntu 20.04/22.04
- Docker & Docker Compose installed

**Quick Start (Summary):**
```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Create docker-compose.yml
# (See Hashnode guide for full configuration)

# Start n8n
docker-compose up -d
```

---

### Option 2: n8n Cloud (Fastest Setup)

Sign up at [n8n.cloud](https://n8n.cloud)

**Plans:**
- **Starter**: €20/month (includes LangChain nodes)
- **Pro**: €50/month (increased executions)

**Steps:**
1. Visit [n8n.cloud](https://n8n.cloud)
2. Click "Start Free Trial"
3. Create account
4. Choose "Starter" plan (LangChain support required)
5. Access your n8n instance instantly

**Pros:**
- Instant deployment
- Managed infrastructure
- Automatic updates
- Built-in backups

**Cons:**
- Monthly cost
- Data stored on n8n servers
- Limited customization

---

### Option 3: Self-Hosted with n8n Docker

For quick local testing:

```bash
# Create data directory
mkdir ~/.n8n

# Run n8n
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Access at: `http://localhost:5678`

**Note**: This is for development only. For production, use Option 1 or 2.

---

## Setup External Services

### Step 1: NextCloud Setup

#### A. Choose Deployment Method

**Option 1: Self-Hosted NextCloud**

Follow [official NextCloud installation guide](https://docs.nextcloud.com/server/latest/admin_manual/installation/)

**Quick Install (Ubuntu):**
```bash
# Install Snap
sudo apt update
sudo apt install snapd

# Install NextCloud
sudo snap install nextcloud

# Access at http://your-server-ip
```

**Option 2: Managed NextCloud Provider**

Recommended providers:
- [Hetzner Cloud](https://www.hetzner.com/storage/nextcloud) - €4/month
- [NextCloud official hosting](https://nextcloud.com/signup/) - €5/month
- [OVHcloud](https://www.ovhcloud.com/) - Various plans

#### B. Create Folder Structure

1. Log into NextCloud
2. Create folders:
   ```
   /Consultations/
   └── Raw Data/
       └── Phase 1_White Paper/
           └── Trade_Union/
               ├── document1.pdf
               ├── document2.pdf
               └── ...
   ```

3. Upload your PDF documents to `Trade_Union/` folder

#### C. Generate App Password for n8n

1. Navigate to **Settings** → **Security**
2. Scroll to "Devices & sessions"
3. Under "App passwords", enter name: `n8n-rag-system`
4. Click "Create new app password"
5. **Copy the password** (you won't see it again)
6. Note your username

**WebDAV URL Format:**
```
https://your-nextcloud-domain.com/remote.php/dav/files/USERNAME/
```

---

### Step 2: Pinecone Setup

#### A. Create Account

1. Visit [pinecone.io](https://www.pinecone.io/)
2. Click "Start Free"
3. Sign up (email or Google)
4. Verify email

#### B. Create Index

1. In Pinecone console, click "Create Index"
2. Configure:
   ```
   Index Name: euairesearch-archive
   Dimensions: 1536
   Metric: cosine
   ```
3. Click "Create Index"

**Free Tier Limits:**
- 1 index
- 100K vectors (~1,000 pages)
- Sufficient for prototype

#### C. Get API Key

1. Click "API Keys" in left sidebar
2. Copy your default API key
3. Note your environment (e.g., `us-west1-gcp`)

**Store securely** - you'll need this for n8n configuration

---

### Step 3: OpenRouter Setup (for Claude Access)

#### A. Create Account

1. Visit [openrouter.ai](https://openrouter.ai/)
2. Click "Sign In" (supports Google, GitHub)
3. Complete registration

#### B. Add Credits

1. Navigate to "Settings" → "Billing"
2. Add credits (minimum $5)
3. Pay-per-use pricing:
   - Claude 3.7 Sonnet: ~$3/1M input tokens
   - Text embeddings: ~$0.10/1M tokens

**Recommended starting amount**: $10 (lasts 100+ queries)

#### C. Get API Key

1. Navigate to "API Keys"
2. Click "Create API Key"
3. Copy the key (starts with `sk-or-...`)

**OpenRouter vs. OpenAI Direct:**

| Feature | OpenRouter | OpenAI Direct |
|---------|-----------|---------------|
| Claude Access | ✅ Yes | ❌ No |
| GPT Models | ✅ Yes | ✅ Yes |
| Pricing | Competitive | Standard |
| Base URL | `https://openrouter.ai/api/v1` | `https://api.openai.com/v1` |

**Recommendation**: Use OpenRouter for Claude access (better for this use case)

---

## Import Workflow to n8n

### Step 1: Download Workflow JSON

1. Clone this repository:
   ```bash
   git clone https://github.com/spunfromsun/eu-ai-act-rag.git
   cd eu-ai-act-rag
   ```

2. Locate workflow file:
   ```
   workflows/n8n-workflow.json
   ```

### Step 2: Import to n8n

1. Open your n8n instance
2. Click "Workflows" in top menu
3. Click "+ Add workflow"
4. Click "..." (three dots) → "Import from File"
5. Select `workflows/n8n-workflow.json`
6. Click "Import"

**Expected Result:**
- Workflow appears with all nodes
- Red "!" icons on nodes with missing credentials
- This is normal - we'll fix in next step

### Step 3: Rename Workflow (Optional)

1. Click workflow name at top
2. Rename to your preference (e.g., "EU AI Act RAG - Production")

---

## Configure Credentials

Now we'll add the credentials for each external service.

### Step 1: NextCloud Credentials

1. Click on any NextCloud node (e.g., "List a folder")
2. In right panel, click "Credential to connect with"
3. Click "- Create New -"
4. Select "NextCloud API"
5. Fill in:
   ```
   Web DAV URL: https://your-nextcloud.com/remote.php/dav/files/USERNAME/
   User: your-username
   Password: your-app-password-from-earlier
   ```
6. Click "Create"
7. **Copy the credential ID** - you'll see it in the dropdown

**Test Connection:**
- Right-click the "List a folder" node
- Click "Execute Node"
- Should return file list from your NextCloud folder

### Step 2: Pinecone Credentials

1. Click on "Pinecone Vector Store" node
2. Click "Credential to connect with"
3. Click "- Create New -"
4. Select "Pinecone API"
5. Fill in:
   ```
   API Key: your-pinecone-api-key
   ```
6. Click "Create"

### Step 3: OpenAI/OpenRouter Credentials

**For OpenRouter (Claude Access):**

1. Click on "OpenAI Chat Model" node
2. Click "Credential to connect with"
3. Click "- Create New -"
4. Select "OpenAI API"
5. Fill in:
   ```
   API Key: your-openrouter-api-key (sk-or-...)
   Base URL: https://openrouter.ai/api/v1
   ```
6. Click "Create"

**Use the same credential** for:
- "Embeddings OpenAI" node
- "Message a model" node

Just select the existing credential from the dropdown.

**Verification:**
All nodes should now have green checkmarks (no more red "!" icons)

---

## Configure Node Parameters

### Step 1: Update NextCloud Path

1. Click "List a folder" node
2. In right panel, update `path`:
   ```
   /Consultations/Raw Data/Phase 1_White Paper/Trade_Union
   ```
   (Adjust to match your NextCloud folder structure)

### Step 2: Update Pinecone Index Name

1. Click "Pinecone Vector Store" node
2. In right panel, set:
   ```
   Pinecone Index: euairesearch-archive
   ```
   (Must match the index name you created in Pinecone)

3. Click "ResearchSearch" node
4. Verify same index name:
   ```
   Pinecone Index: euairesearch-archive
   ```

### Step 3: Verify LLM Configuration

1. Click "OpenAI Chat Model" node
2. Verify settings:
   ```
   Model: anthropic/claude-3.7-sonnet:thinking
   Temperature: 0.1
   Max Tokens: 1000
   Top P: 0.1
   ```

**Don't change** unless you have specific requirements.

### Step 4: Review System Prompt (Optional)

1. Click "AI Agent" node
2. Review "System Message":
   ```
   Role: You are an expert qualitative research assistant...
   ```

**Customization Options:**
- Change number of documents (default: 10)
- Adjust tone (e.g., "friendly" instead of "objective")
- Add domain-specific instructions

### Step 5: Configure Chat Interface

1. Click "When chat message received" node
2. Customize (optional):
   ```
   Title: EU AI Act White Paper Consultations Research Assistant
   Subtitle: Ask me anything about the Phase 1 Trade Union Attachments
   Initial Messages: Hi Gwen, \nHow can I help?
   ```

---

## Test the Pipeline

### Test 1: Data Ingestion

**Purpose**: Verify documents are processed and stored in Pinecone

**Steps:**

1. Click "When clicking 'Execute workflow'" node
2. Click "Execute Node" (or "Test workflow" button)
3. Watch workflow execution:
   - Green checkmarks = success
   - Red X = error (see error message)

**Expected Output:**
- "List a folder": Returns list of PDF files
- "Filter": Shows only .pdf files
- "Limit": Shows first 10 documents
- "Extract from File": Shows extracted text
- "Code in JavaScript": Shows page chunks with metadata
- "Pinecone Vector Store": Shows "Inserted X vectors"

**Verification:**
1. Go to Pinecone console
2. Click your index (`euairesearch-archive`)
3. Check "Vector Count" - should show number of chunks (e.g., 500)

**Troubleshooting:**
- If "List a folder" fails: Check NextCloud credentials and path
- If "Pinecone Vector Store" fails: Check API key and index name
- If no vectors inserted: Check earlier nodes for errors

---

### Test 2: Chat Interface

**Purpose**: Verify query pipeline works end-to-end

**Steps:**

1. In workflow editor, click "Save" to save workflow
2. Toggle "Active" switch (top right) to **ON**
3. Click "When chat message received" node
4. Look for "Production URL" in right panel
5. Copy the webhook URL (e.g., `https://your-n8n.com/webhook/abc123`)
6. Open URL in new browser tab

**Expected Result:**
- Chat interface appears
- Shows title: "EU AI Act White Paper Consultations Research Assistant"
- Shows initial message: "Hi Gwen, How can I help?"

**Send Test Query:**
```
What documents are available in the database?
```

**Expected Response:**
- AI lists documents with titles
- Response appears within 3-5 seconds
- No errors shown

**Advanced Test Query:**
```
Which documents mention "transparency"? Provide page citations.
```

**Expected Response:**
- Lists documents mentioning transparency
- Includes citations: (Source: filename.pdf, Page: X)

---

### Test 3: Citation Accuracy

**Purpose**: Verify citations are correct and formatted properly

**Test Query:**
```
Find a verbatim quote about "AI risk" and cite the exact page.
```

**Check:**
- [ ] Quote is verbatim (not paraphrased)
- [ ] Citation format: `(Source: [Filename], Page: [Number])`
- [ ] Page number is included

**If Citations Missing:**
1. Check system prompt in AI Agent node
2. Verify metadata in JavaScript node output
3. Check source stamp prepending in code

---

## Troubleshooting

### Common Issues

#### Issue 1: "Credential not found" Error

**Cause**: Workflow uses placeholder credential IDs

**Solution:**
1. Click each node with red "!" icon
2. Select your newly created credential from dropdown
3. Save workflow

---

#### Issue 2: NextCloud "401 Unauthorized"

**Cause**: Incorrect credentials or WebDAV URL

**Solution:**
1. Verify WebDAV URL format:
   ```
   https://your-domain.com/remote.php/dav/files/USERNAME/
   ```
2. Check username matches (case-sensitive)
3. Regenerate app password if needed
4. Test credentials in browser:
   ```
   https://your-domain.com/remote.php/dav/files/USERNAME/
   ```
   (Should prompt for login)

---

#### Issue 3: "Pinecone index not found"

**Cause**: Index name mismatch or index not created

**Solution:**
1. Go to Pinecone console
2. Verify index exists and name matches exactly
3. Check index status (must be "Ready")
4. Update node parameter to match index name

---

#### Issue 4: "OpenAI API Error: Invalid model"

**Cause**: Model not available via selected API

**Solution:**
1. If using OpenRouter:
   - Verify base URL: `https://openrouter.ai/api/v1`
   - Check credits balance
   - Try alternative model: `anthropic/claude-3.5-sonnet`
2. If using OpenAI direct:
   - Claude not available - switch to `gpt-4-turbo`
   - Or switch to OpenRouter for Claude access

---

#### Issue 5: No Vectors Inserted

**Cause**: Limit node or filter node blocking documents

**Solution:**
1. Check "Limit" node output - is it showing documents?
2. Check "Filter" node - verify .pdf files pass through
3. Remove "Limit" node temporarily for testing
4. Check NextCloud folder has PDF files

---

#### Issue 6: Chat Interface Not Loading

**Cause**: Workflow not active or webhook misconfigured

**Solution:**
1. Verify workflow "Active" toggle is ON
2. Check webhook URL is correct
3. Try accessing from incognito/private window
4. Check n8n logs for errors:
   ```bash
   docker logs n8n
   ```

---

#### Issue 7: Slow Query Responses (>10 seconds)

**Cause**: Large Top-K, slow embedding API, or network latency

**Solution:**
1. Reduce Top-K in ResearchSearch node (try 8 instead of 12)
2. Check OpenRouter status page
3. Verify Pinecone region matches your location
4. Reduce max_tokens in LLM node (try 500)

---

#### Issue 8: Hallucinated Citations

**Cause**: System prompt not enforced or LLM ignoring instructions

**Solution:**
1. Lower temperature (try 0.05 instead of 0.1)
2. Add to system prompt:
   ```
   CRITICAL: NEVER invent page numbers. If you don't see a page number in the metadata, say "Page number not available".
   ```
3. Consider switching to Claude 3 Opus (better instruction following)

---

### Debug Mode

Enable detailed logging:

1. Go to workflow settings (gear icon)
2. Enable "Save Execution Data"
3. Re-run workflow
4. Click "Executions" tab
5. View detailed logs for each node

---

## Production Deployment Checklist

Before going live:

- [ ] Test with 10+ diverse queries
- [ ] Verify citation accuracy manually (spot check 5 responses)
- [ ] Enable workflow execution data for monitoring
- [ ] Set up error notifications (n8n error workflow)
- [ ] Add authentication to chat interface (if public-facing)
- [ ] Monitor API costs (OpenRouter, Pinecone)
- [ ] Create backup of workflow JSON
- [ ] Document any customizations made
- [ ] Test webhook from different networks (firewall check)
- [ ] Set up SSL for n8n (if self-hosted)

---

## Scaling Recommendations

### For Heavy Usage (100+ queries/day):

1. **Upgrade Pinecone**: Pay-as-you-go for unlimited vectors
2. **Increase Top-K**: Try 15-20 for better coverage
3. **Add Caching**: Cache common queries (n8n has caching nodes)
4. **Load Balancing**: Run multiple n8n instances behind nginx

### For Large Corpora (1,000+ documents):

1. **Batch Ingestion**: Process in chunks of 50 documents
2. **Incremental Updates**: Only process new/changed files
3. **Namespace Separation**: Use Pinecone namespaces for different doc sets
4. **Monitoring**: Track vector count, query latency, error rate

### For Multi-User:

1. **Authentication**: Add user auth to chat interface
2. **Rate Limiting**: Prevent abuse (n8n rate limit nodes)
3. **User Tracking**: Log queries for analytics
4. **Personalization**: Store user preferences in database

---

## Next Steps

After successful setup:

1. **Read [Usage Examples](usage-examples.md)** - Learn query patterns
2. **Review [Architecture](architecture.md)** - Understand how it works
3. **Customize System Prompt** - Adapt to your research domain
4. **Add More Documents** - Upload to NextCloud and re-run ingestion
5. **Share with Team** - Send webhook URL to collaborators

---

## Getting Help

If you encounter issues not covered here:

1. Check [GitHub Issues](https://github.com/spunfromsun/eu-ai-act-rag/issues)
2. Review [n8n Community Forum](https://community.n8n.io/)
3. Check [Pinecone Documentation](https://docs.pinecone.io/)
4. Open a new issue with:
   - Error message
   - Node where error occurred
   - n8n version
   - Workflow execution log

---

## Summary

You should now have:

✅ n8n instance running (self-hosted or cloud)  
✅ NextCloud with PDF documents  
✅ Pinecone index with embedded vectors  
✅ OpenRouter API access  
✅ Working chat interface  
✅ Tested query pipeline

**Total Setup Time**: ~30-60 minutes

**Next**: Start querying your consultation documents! See [Usage Examples](usage-examples.md) for query patterns.
