---
title: 'Building a RAG pipeline that survives real documents'
description: 'Chunking, provider abstraction, vector search, and async ingestion: the parts of a RAG system that decide whether answers are any good.'
pubDate: 'Dec 1 2026'
---

Most RAG demos work because the demo documents are clean. Real documents have tables, headers, footnotes, scanned pages, and sections that only make sense next to the section before them. A pipeline that handles those is mostly boring engineering, and the boring parts decide answer quality far more than the choice of model.

## Retrieval quality starts at chunking

If a chunk is a random 500-token window, the retriever returns text that starts mid-sentence and ends mid-thought. The model then answers from fragments.

What works better is chunking along the document's own structure:

1. **Parse into structure.** Extract headings, paragraphs, tables, and lists instead of one flat string. A layout-aware PDF parser pays for itself here.
2. **Build a tree.** Sections contain subsections, which contain paragraphs. Each node knows its parent.
3. **Normalize.** Clean whitespace, repair broken line wraps, and drop page headers and footers that repeat on every page.
4. **Chunk with context.** Cut chunks at natural boundaries and carry the heading path with each one, such as "Safety > Handling > Storage". A chunk that says "keep below 25°C" is useless alone and useful with its path.

Keep chunks small enough to be specific and large enough to stand alone. Then measure, because the right size depends on your documents.

## Make providers swappable

Embedding models and LLMs change faster than the rest of your system. If provider code is spread through your pipeline, every swap is a rewrite.

Define two small interfaces, one for embeddings and one for generation, and put each provider behind them. Adding a backend then means implementing one class and registering it. This gives you three things:

- **Cheap experiments.** Compare a hosted embedding model against a local one on your own documents, not on a leaderboard.
- **Local development without keys.** A deterministic mock provider lets you run the whole pipeline offline and keeps tests fast and repeatable.
- **Routing.** Pick a provider by model name, so one deployment can serve hosted and self-hosted models side by side.

One rule: never mix embeddings from different models in the same index. Vectors from two models aren't comparable, so record the model name with every vector and refuse to query across them.

## Keep ingestion off the request path

Parsing and embedding a large PDF takes a long time. Do it in the request and your API times out. Put ingestion on a queue instead: the API accepts the upload, returns a job id, and a worker (Celery with Redis is a common pairing) does the work in the background.

Design the worker for failure. Make each step idempotent so a retry doesn't duplicate chunks, store status per document, and make it easy to re-ingest one document after you improve the parser.

## Vector search is the easy part

Any modern vector store handles similarity search well. A few habits matter more than which one you pick:

- **Store metadata with each chunk:** source document, page, section path, and ingestion time. You'll need them for filtering and for citations.
- **Filter before you rank** when you can. Restricting to one document set beats hoping similarity finds the right one.
- **Return sources with every answer.** Users trust cited answers, and you can only debug retrieval when you can see which chunks were used.

## Conversation state

Follow-up questions like "what about the second one?" need history. Keep threaded conversations with persisted sessions, and rewrite the follow-up into a standalone query before retrieval. Retrieving on the raw follow-up finds nothing useful.

## Evaluate with your own questions

Write down fifty real questions, with the document and passage that answer each. Run them after every change to the chunker, the embedding model, or the prompt. Check two things separately: did retrieval return the right passage, and did the model use it correctly. Those fail for different reasons and have different fixes.

## Where to start

Get one document type ingesting cleanly with structure-aware chunking, behind provider interfaces, with sources shown. Add the queue once uploads get slow. Most RAG quality problems are chunking and evaluation problems, not model problems.
