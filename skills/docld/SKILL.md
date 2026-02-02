---
name: docld
description: Use when the user is building with or asking about DocLD: document intelligence (parse, extract, chat, knowledge bases, workflows). Help with API usage, schemas, RAG, and product docs.
---

# DocLD — Product and API guidance

Use this skill when helping users integrate or use **DocLD**, a document intelligence platform. Focus on the **product offering** and **public API**, not internal implementation.

## What DocLD is

DocLD transforms unstructured documents (PDFs, images, spreadsheets, presentations) into structured data. Users can:

- **Parse** — Extract text, tables, and layout; OCR for images and scanned docs; semantic chunking
- **Extract** — Pull specific fields using schema-based, AI-powered extraction with confidence scores
- **Chat** — RAG-powered Q&A over documents with citations
- **Knowledge bases** — Organize documents for semantic search
- **Workflows** — Automate processing with triggers and integrations
- **Generate** — Create documents from templates and data
- **Split** — Split documents into sections
- **Edit** — Fill forms with natural language
- **Comparison** — Compare documents and extractions
- **Analytics** — Track usage, quality, and costs

## How to help users

1. **API and quickstart** — Point to parse, upload, extract, chat, and knowledge-base endpoints. Auth is `Authorization: Bearer YOUR_API_KEY`. Base URL is the user's deployment (e.g. `https://your-app.vercel.app`).
2. **Concepts** — Explain upload → parse → chunk → embed → index → query when relevant. Describe schemas for extraction, sessions for chat, and knowledge bases for RAG.
3. **Docs** — If a DocLD docs search tool (e.g. SearchDocLdDocumentation) is available, use it to find API reference, guides, and feature docs. Otherwise use the official DocLD documentation site or in-repo docs under `content/`, `app/docs/`, or API reference pages.
4. **Use cases** — DocLD is used for financial (invoices, statements), insurance (claims, policies), healthcare (lab reports, records), legal (contracts, due diligence), HR (resumes, routing), and similar document workflows.
5. **Compliance** — DocLD supports GDPR, HIPAA, and ISO 27001; point users to the compliance docs for data handling, export, and access controls.

Keep answers focused on what users can do with DocLD (APIs, features, docs). Do not reference or infer internal services, vendors, or tech stack.
