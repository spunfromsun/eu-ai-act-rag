# Usage Examples

This guide provides practical examples of how to query the RAG system and interpret its responses. All examples use the EU AI Act Phase 1 Trade Union consultation documents.

## Table of Contents

- [Query Patterns](#query-patterns)
- [Example Queries](#example-queries)
- [Interpreting Citations](#interpreting-citations)
- [Best Practices](#best-practices)

## Query Patterns

### 1. Topic Overview Queries

Ask broad questions to get a general understanding of stakeholder positions:

```
What are the main concerns raised by trade unions about AI regulation?
```

```
How do trade unions view the role of worker participation in AI governance?
```

### 2. Specific Issue Queries

Focus on particular aspects of the AI Act:

```
What do trade unions say about transparency requirements for AI systems?
```

```
What positions are expressed regarding high-risk AI classification?
```

### 3. Comparative Queries

Explore different perspectives within the consultation:

```
Are there different views on enforcement mechanisms?
```

```
What are the competing perspectives on self-regulation vs. mandatory compliance?
```

### 4. Evidence-Based Queries

Request specific examples or evidence:

```
What concrete examples of AI harms are mentioned in the submissions?
```

```
What evidence is provided about the impact of AI on employment?
```

## Example Queries

### Example 1: AI Risk Assessment

**Query:**
```
What specific risks related to AI systems are identified by trade unions?
```

**Expected Response Pattern:**

The system will return citations from multiple documents, structured like:

> Trade unions identify several key risks associated with AI systems in the workplace:
>
> **Discrimination and Bias**: Concerns about AI systems perpetuating or amplifying existing biases in hiring, promotion, and performance evaluation (Source: ETUC_Response.pdf, Page: 4)
>
> **Surveillance and Privacy**: Risks related to excessive workplace monitoring and employee data collection through AI-powered surveillance tools (Source: UNI_Global_Submission.pdf, Page: 7)
>
> **Job Displacement**: Potential for automation to eliminate jobs without adequate transition support or retraining programs (Source: ETUC_Response.pdf, Page: 12)
>
> **Algorithmic Management**: Concerns about opaque decision-making in work allocation, scheduling, and performance management (Source: IG_Metall_Response.pdf, Page: 3)

This example is demonstrated in the screenshot `screenshots/query-example-ai-risk.png`.

### Example 2: Worker Participation Rights

**Query:**
```
What do submissions say about worker consultation in AI deployment?
```

**Expected Response Pattern:**

> Multiple submissions emphasize the importance of worker participation:
>
> Trade unions call for mandatory consultation with workers and their representatives before AI systems are deployed in the workplace (Source: ETUC_Response.pdf, Page: 8). This includes the right to information about how AI systems work, what data they collect, and how decisions are made (Source: UNI_Global_Submission.pdf, Page: 5).
>
> Some submissions propose specific mechanisms such as works councils having veto rights over high-risk AI deployments (Source: IG_Metall_Response.pdf, Page: 11).

### Example 3: Transparency Requirements

**Query:**
```
What transparency measures do trade unions recommend for AI systems?
```

**Expected Response Pattern:**

> Trade union submissions recommend several transparency measures:
>
> - **Algorithmic Explainability**: AI systems should provide understandable explanations for decisions affecting workers (Source: ETUC_Response.pdf, Page: 15)
> - **Data Disclosure**: Employers must disclose what data is collected, how it's used, and how long it's retained (Source: UNI_Global_Submission.pdf, Page: 9)
> - **Impact Assessments**: Mandatory assessments before deployment, shared with worker representatives (Source: ETUC_Response.pdf, Page: 18)
> - **Documentation**: Comprehensive documentation of AI system design, training data, and performance metrics (Source: IG_Metall_Response.pdf, Page: 6)

### Example 4: Enforcement Mechanisms

**Query:**
```
What enforcement mechanisms are proposed in the trade union submissions?
```

**Expected Response Pattern:**

> Submissions propose various enforcement mechanisms:
>
> Strong regulatory oversight through dedicated national authorities with adequate resources and expertise (Source: ETUC_Response.pdf, Page: 22). Trade unions should have the right to file complaints and trigger investigations (Source: UNI_Global_Submission.pdf, Page: 14).
>
> Sanctions for non-compliance should be substantial enough to deter violations, with specific penalties for breaches affecting worker rights (Source: ETUC_Response.pdf, Page: 24).

## Interpreting Citations

### Citation Format

All citations follow this strict format:
```
(Source: [Filename], Page: [Number])
```

Example:
```
(Source: ETUC_Response.pdf, Page: 12)
```

### Understanding Source Context

- **ETUC**: European Trade Union Confederation (EU-level umbrella organization)
- **UNI Global**: Global union federation for skills and services sectors
- **IG Metall**: German metalworkers' union (largest industrial union in Europe)
- Individual union submissions represent specific sectoral or national perspectives

### Page Number Accuracy

Page numbers reference the original PDF pagination as extracted by the system. When reviewing the source documents:

1. Open the PDF from NextCloud: `/Consultations/Raw Data/Phase 1_White Paper/Trade_Union/`
2. Navigate to the cited page number
3. Verify the quote in context

### Multiple Citations

When the response includes multiple citations, it indicates:
- **Same point, multiple sources**: Consensus across different organizations
- **Different points, different sources**: Diverse perspectives on related issues
- **Sequential pages, same source**: Extended argument spanning multiple pages

## Best Practices

### Crafting Effective Queries

**✅ Good Query Patterns:**
- Specific and focused: "What are the proposed rights for workers subject to AI-based decisions?"
- Open-ended but bounded: "What concerns are raised about AI in recruitment?"
- Evidence-seeking: "What examples of algorithmic management are discussed?"

**❌ Avoid:**
- Overly broad: "Tell me everything about AI" (too general)
- Yes/no questions: "Do trade unions support AI regulation?" (use: "What positions do trade unions take on AI regulation?")
- Multi-part questions: Break complex queries into separate questions

### Verifying Information

1. **Check Citations**: Always verify important claims by reviewing the source documents
2. **Cross-Reference**: Compare similar claims across multiple submissions
3. **Context Matters**: Consider the broader context of each submission's arguments
4. **Timestamp Awareness**: Remember these are Phase 1 (White Paper) submissions from 2020

### Working with Response Limits

The system is configured with:
- **Max Tokens**: 1000 (approximately 750 words)
- **Top-K**: 12 most relevant chunks retrieved

For comprehensive topics:
- Break into multiple specific queries
- Start broad, then drill down into interesting areas
- Ask follow-up questions to explore specific citations

### Using Chat Memory

The system maintains a **10-message conversation window**:

```
You: What are the main AI risks identified?
Assistant: [Response with citations]

You: Tell me more about the surveillance concerns you mentioned
Assistant: [Focused response using conversation context]
```

This allows natural follow-up questions without repeating context.

## Advanced Query Techniques

### Temporal Queries

Ask about the state of discussions in this Phase 1 consultation:

```
What emerging issues about AI are mentioned that weren't well-defined yet?
```

### Stakeholder-Specific Queries

Focus on particular organizations:

```
What unique perspectives does IG Metall bring to the discussion?
```

### Policy Mechanism Queries

Explore specific regulatory approaches:

```
What do submissions say about the role of collective bargaining in AI governance?
```

### Gap Analysis Queries

Identify what wasn't discussed:

```
Are there any mentions of AI and climate/environmental concerns?
```

## Troubleshooting Common Issues

### No Results or Incomplete Answers

**Problem**: Query returns "no relevant information found"

**Solutions**:
- Rephrase using different terminology (e.g., "algorithms" vs. "AI systems")
- Broaden the query scope
- Check if the topic was actually covered in Phase 1 Trade Union submissions

### Generic Responses Without Citations

**Problem**: Response lacks specific citations

**Cause**: The system prompt enforces citations, so this is rare. If it occurs:
- The query may be too broad
- The topic may not be directly addressed in the documents

**Solution**: Narrow the query to specific aspects

### Repetitive Citations

**Problem**: Same sources cited repeatedly

**Cause**: Limited document set (Trade Union folder only)

**Context**: This is expected - the system is analyzing a focused subset of Phase 1 submissions. For broader coverage, ingest additional document folders.

## Example Workflow: Deep Dive Research

Here's how to conduct comprehensive research on a topic:

### Step 1: Overview
```
Query: What are the main concerns about AI in the workplace?
```

### Step 2: Drill Down
Based on the overview response, explore specific concerns:
```
Query: What specific examples of discriminatory AI systems are mentioned?
Query: How do submissions propose addressing algorithmic transparency?
```

### Step 3: Cross-Reference
```
Query: Are there different perspectives between EU-level and national unions?
```

### Step 4: Policy Analysis
```
Query: What concrete regulatory mechanisms are proposed?
```

### Step 5: Verification
Review original PDFs for the most important citations to verify context and accuracy.

---

## Related Documentation

- [Architecture Overview](architecture.md) - Understanding how the RAG system works
- [Setup Guide](setup-guide.md) - Deploying and configuring the system
- [API Integration](api-integration.md) - Configuring external services

## Questions or Issues?

This RAG system is part of the broader [EU AI Act Consultation Analysis](https://github.com/spunfromsun/eu-ai-act-consultation-analysis) project. For questions about the underlying data processing and statistical analysis, refer to that repository.
