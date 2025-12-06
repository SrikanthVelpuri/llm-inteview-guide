# 05. RAG Architecture (Indexing, Chunking, Scoring)

## 🧠 Core Intuition

**What is RAG?**
Retrieval-Augmented Generation (RAG) combines the knowledge retrieval from external sources with the generation capabilities of LLMs. Instead of relying solely on the model's training data, RAG fetches relevant information at query time.

**Why does it matter?**
- Access up-to-date information beyond training cutoff
- Reduce hallucinations by grounding in sources
- Enable domain-specific knowledge without fine-tuning
- Provide citations and transparency
- More cost-effective than retraining

---

## 📊 RAG Architecture Overview

```mermaid
flowchart TB
    subgraph "Indexing Pipeline (Offline)"
        D1[Documents] --> D2[Chunking]
        D2 --> D3[Embedding]
        D3 --> D4[(Vector Store)]
    end
    
    subgraph "Query Pipeline (Online)"
        Q1[User Query] --> Q2[Query Embedding]
        Q2 --> Q3[Retrieval]
        D4 --> Q3
        Q3 --> Q4[Reranking]
        Q4 --> Q5[Context Assembly]
    end
    
    subgraph "Generation"
        Q5 --> G1[Prompt + Context]
        Q1 --> G1
        G1 --> G2[LLM]
        G2 --> G3[Response]
    end
    
    style D4 fill:#e3f2fd
    style G3 fill:#c8e6c9
```

---

## 📄 Chunking Strategies

```mermaid
graph TB
    subgraph "Chunking Methods"
        subgraph Fixed["Fixed Size"]
            F1["500 tokens<br/>100 overlap"]
            F2["Simple, predictable"]
            F3["May split mid-sentence"]
        end
        
        subgraph Semantic["Semantic"]
            S1["Split by meaning"]
            S2["Preserve concepts"]
            S3["Variable size"]
        end
        
        subgraph Structure["Structure-Aware"]
            ST1["Headers, paragraphs"]
            ST2["Preserve hierarchy"]
            ST3["Document-specific"]
        end
        
        subgraph Recursive["Recursive"]
            R1["Try large chunks"]
            R2["Split if too big"]
            R3["Maintain context"]
        end
    end
```

### Chunking Decision Matrix

| Strategy | Best For | Chunk Size | Overlap |
|----------|----------|------------|---------|
| **Fixed** | Homogeneous docs | 256-1024 tokens | 10-20% |
| **Semantic** | Technical content | Variable | Sentence boundary |
| **Paragraph** | Articles, reports | Natural breaks | None |
| **Recursive** | Mixed content | 512 max, split if needed | 50-100 tokens |
| **Document** | Short docs (<512 tokens) | Full document | N/A |

---

## 🔍 Retrieval Architecture

```mermaid
flowchart LR
    subgraph "Query Processing"
        Q[Query] --> QE[Query Expansion]
        QE --> QR[Query Rewriting]
        QR --> QV[Query Vectors]
    end
    
    subgraph "Multi-Stage Retrieval"
        QV --> S1[Stage 1: Fast Recall]
        S1 --> S2[Stage 2: Reranking]
        S2 --> S3[Stage 3: Filtering]
    end
    
    subgraph "Results"
        S3 --> R[Top-K Chunks]
        R --> C[Context Window]
    end
    
    style Q fill:#fff9c4
    style C fill:#c8e6c9
```

### Retrieval Stages Explained

```mermaid
sequenceDiagram
    participant Q as Query
    participant VS as Vector Store
    participant RR as Reranker
    participant F as Filter
    participant LLM as LLM
    
    Q->>VS: Embed query, ANN search
    VS->>VS: Retrieve top-100 (fast)
    VS->>RR: Candidate chunks
    RR->>RR: Cross-encoder scoring
    RR->>F: Top-20 reranked
    F->>F: Metadata filter, dedupe
    F->>LLM: Top-5 final chunks
    LLM->>LLM: Generate with context
```

---

## 📈 Scoring & Ranking

```mermaid
graph TB
    subgraph "Scoring Methods"
        subgraph Dense["Dense Retrieval"]
            DE1["Embedding similarity"]
            DE2["Semantic matching"]
            DE3["Cosine/Dot product"]
        end
        
        subgraph Sparse["Sparse Retrieval"]
            SP1["BM25"]
            SP2["TF-IDF"]
            SP3["Keyword matching"]
        end
        
        subgraph Hybrid["Hybrid"]
            H1["Dense + Sparse"]
            H2["Reciprocal Rank Fusion"]
            H3["Best of both"]
        end
        
        subgraph Rerank["Reranking"]
            RR1["Cross-encoder"]
            RR2["Query-doc attention"]
            RR3["Higher accuracy"]
        end
    end
    
    Dense --> Hybrid
    Sparse --> Hybrid
    Hybrid --> Rerank
```

### Scoring Formula Reference

| Method | Formula | Characteristics |
|--------|---------|-----------------|
| **Cosine** | `cos(q,d) = q·d / (‖q‖‖d‖)` | -1 to 1, angle-based |
| **BM25** | `Σ IDF(t) × (tf × (k1+1)) / (tf + k1×(1-b+b×dl/avgdl))` | Term frequency, doc length |
| **RRF** | `Σ 1/(k + rank_i)` | Combines multiple rankings |
| **Cross-encoder** | `score = model(concat(q,d))` | Most accurate, slowest |

---

## 🏗️ Advanced RAG Patterns

### Multi-Query RAG

```mermaid
flowchart TB
    Q[Original Query] --> MQ[Query Generator LLM]
    MQ --> Q1[Query Variant 1]
    MQ --> Q2[Query Variant 2]
    MQ --> Q3[Query Variant 3]
    
    Q1 --> R1[Retrieve]
    Q2 --> R2[Retrieve]
    Q3 --> R3[Retrieve]
    
    R1 & R2 & R3 --> M[Merge & Dedupe]
    M --> RR[Rerank]
    RR --> C[Final Context]
    
    style MQ fill:#e1f5fe
    style C fill:#c8e6c9
```

### Hierarchical RAG

```mermaid
flowchart TB
    subgraph "Document Hierarchy"
        D[Document] --> S1[Section 1]
        D --> S2[Section 2]
        S1 --> C1[Chunk 1.1]
        S1 --> C2[Chunk 1.2]
        S2 --> C3[Chunk 2.1]
        S2 --> C4[Chunk 2.2]
    end
    
    subgraph "Retrieval Strategy"
        Q[Query] --> L1[Level 1: Document Match]
        L1 --> L2[Level 2: Section Match]
        L2 --> L3[Level 3: Chunk Match]
    end
    
    subgraph "Context Assembly"
        L3 --> CA[Include parent context]
        CA --> PC[Chunk + Section Summary + Doc Title]
    end
```

### Self-RAG (Reflective)

```mermaid
flowchart TB
    Q[Query] --> R1[Initial Retrieval]
    R1 --> G1[Generate Draft]
    G1 --> CR{Critique: Need more info?}
    CR -->|Yes| R2[Targeted Retrieval]
    R2 --> G2[Revise Answer]
    G2 --> CR
    CR -->|No| F[Final Answer]
    
    style CR fill:#fff9c4
    style F fill:#c8e6c9
```

---

## 💾 Indexing Strategies

```mermaid
graph TB
    subgraph "Index Types"
        subgraph Primary["Primary Index"]
            PI1["Full document embeddings"]
            PI2["Main retrieval source"]
        end
        
        subgraph Secondary["Secondary Indices"]
            SI1["Metadata index"]
            SI2["Keyword index (BM25)"]
            SI3["Entity index"]
        end
        
        subgraph Specialized["Specialized"]
            SP1["Summary index"]
            SP2["Q&A pairs index"]
            SP3["Hierarchy index"]
        end
    end
    
    Primary --> |Hybrid| Secondary
    Secondary --> |Enrich| Specialized
```

### Index Update Strategies

```mermaid
flowchart LR
    subgraph "Update Approaches"
        A[Full Reindex] --> |Periodic| DB[(Index)]
        B[Incremental] --> |Real-time| DB
        C[Hybrid] --> |Batch + Stream| DB
    end
    
    subgraph "Considerations"
        D[Consistency]
        E[Latency]
        F[Cost]
    end
    
    A --> D
    B --> E
    C --> F
```

---

## 💻 Code Examples

### Complete RAG Pipeline

```python
from dataclasses import dataclass
from typing import List, Optional
import numpy as np

@dataclass
class Chunk:
    id: str
    text: str
    embedding: Optional[np.ndarray] = None
    metadata: dict = None
    
@dataclass
class RetrievalResult:
    chunk: Chunk
    score: float
    retrieval_method: str

class RAGPipeline:
    def __init__(
        self,
        embedder,
        vector_store,
        reranker=None,
        llm=None
    ):
        self.embedder = embedder
        self.vector_store = vector_store
        self.reranker = reranker
        self.llm = llm
    
    # ============ INDEXING ============
    
    def chunk_document(
        self, 
        text: str, 
        chunk_size: int = 512,
        overlap: int = 50
    ) -> List[str]:
        """Split document into overlapping chunks."""
        words = text.split()
        chunks = []
        
        for i in range(0, len(words), chunk_size - overlap):
            chunk = " ".join(words[i:i + chunk_size])
            if chunk:
                chunks.append(chunk)
        
        return chunks
    
    def index_documents(self, documents: List[dict]):
        """Index documents into vector store."""
        all_chunks = []
        
        for doc in documents:
            # Chunk the document
            text_chunks = self.chunk_document(doc["content"])
            
            for i, chunk_text in enumerate(text_chunks):
                chunk = Chunk(
                    id=f"{doc['id']}_chunk_{i}",
                    text=chunk_text,
                    metadata={
                        "doc_id": doc["id"],
                        "source": doc.get("source"),
                        "chunk_index": i
                    }
                )
                all_chunks.append(chunk)
        
        # Batch embed
        texts = [c.text for c in all_chunks]
        embeddings = self.embedder.encode(texts, batch_size=32)
        
        for chunk, emb in zip(all_chunks, embeddings):
            chunk.embedding = emb
        
        # Store in vector database
        self.vector_store.upsert(all_chunks)
        
        return len(all_chunks)
    
    # ============ RETRIEVAL ============
    
    def retrieve(
        self,
        query: str,
        top_k: int = 10,
        rerank_top_k: int = 5,
        filters: dict = None
    ) -> List[RetrievalResult]:
        """Multi-stage retrieval with optional reranking."""
        
        # Stage 1: Dense retrieval
        query_embedding = self.embedder.encode([query])[0]
        candidates = self.vector_store.search(
            query_embedding,
            top_k=top_k * 2,  # Over-retrieve for reranking
            filters=filters
        )
        
        # Stage 2: Reranking (if available)
        if self.reranker and len(candidates) > rerank_top_k:
            candidates = self._rerank(query, candidates, rerank_top_k)
        
        # Stage 3: Take top-k
        return candidates[:top_k]
    
    def _rerank(
        self,
        query: str,
        candidates: List[RetrievalResult],
        top_k: int
    ) -> List[RetrievalResult]:
        """Rerank candidates using cross-encoder."""
        pairs = [(query, c.chunk.text) for c in candidates]
        scores = self.reranker.predict(pairs)
        
        for candidate, score in zip(candidates, scores):
            candidate.score = score
            candidate.retrieval_method = "reranked"
        
        return sorted(candidates, key=lambda x: x.score, reverse=True)[:top_k]
    
    # ============ GENERATION ============
    
    def generate(
        self,
        query: str,
        context_chunks: List[RetrievalResult],
        system_prompt: str = None
    ) -> str:
        """Generate response using retrieved context."""
        
        # Build context
        context = "\n\n".join([
            f"[Source {i+1}]: {r.chunk.text}"
            for i, r in enumerate(context_chunks)
        ])
        
        # Build prompt
        default_system = """Answer based on the provided context. 
        If the context doesn't contain the answer, say so.
        Cite sources using [Source N] format."""
        
        prompt = f"""{system_prompt or default_system}

Context:
{context}

Question: {query}

Answer:"""
        
        # Generate
        response = self.llm.complete(prompt)
        return response
    
    # ============ FULL PIPELINE ============
    
    def query(
        self,
        query: str,
        top_k: int = 5,
        filters: dict = None
    ) -> dict:
        """Execute full RAG pipeline."""
        
        # Retrieve
        results = self.retrieve(query, top_k=top_k, filters=filters)
        
        # Generate
        answer = self.generate(query, results)
        
        return {
            "answer": answer,
            "sources": [
                {
                    "text": r.chunk.text[:200] + "...",
                    "score": r.score,
                    "metadata": r.chunk.metadata
                }
                for r in results
            ]
        }


# Usage example
from sentence_transformers import SentenceTransformer
from qdrant_client import QdrantClient

embedder = SentenceTransformer('all-MiniLM-L6-v2')
vector_store = QdrantClient(":memory:")

pipeline = RAGPipeline(
    embedder=embedder,
    vector_store=vector_store,
    llm=OpenAIClient()
)

# Index
documents = [
    {"id": "doc1", "content": "Long document text...", "source": "manual.pdf"},
    {"id": "doc2", "content": "Another document...", "source": "guide.pdf"}
]
pipeline.index_documents(documents)

# Query
result = pipeline.query("How do I reset my password?")
print(result["answer"])
```

### Advanced Chunking Strategies

```python
from typing import List
import re

class ChunkingStrategies:
    
    @staticmethod
    def fixed_size(text: str, size: int = 512, overlap: int = 50) -> List[str]:
        """Simple fixed-size chunking with overlap."""
        words = text.split()
        chunks = []
        for i in range(0, len(words), size - overlap):
            chunks.append(" ".join(words[i:i + size]))
        return [c for c in chunks if c.strip()]
    
    @staticmethod
    def semantic_sentences(text: str, max_size: int = 512) -> List[str]:
        """Chunk by sentences, respecting max size."""
        sentences = re.split(r'(?<=[.!?])\s+', text)
        chunks = []
        current_chunk = []
        current_size = 0
        
        for sentence in sentences:
            sentence_size = len(sentence.split())
            
            if current_size + sentence_size > max_size and current_chunk:
                chunks.append(" ".join(current_chunk))
                current_chunk = [sentence]
                current_size = sentence_size
            else:
                current_chunk.append(sentence)
                current_size += sentence_size
        
        if current_chunk:
            chunks.append(" ".join(current_chunk))
        
        return chunks
    
    @staticmethod
    def recursive(
        text: str,
        separators: List[str] = ["\n\n", "\n", ". ", " "],
        max_size: int = 512
    ) -> List[str]:
        """Recursively split text using hierarchy of separators."""
        
        def _split(text: str, sep_idx: int) -> List[str]:
            if len(text.split()) <= max_size:
                return [text] if text.strip() else []
            
            if sep_idx >= len(separators):
                # Force split at max_size
                words = text.split()
                return [" ".join(words[i:i+max_size]) 
                        for i in range(0, len(words), max_size)]
            
            sep = separators[sep_idx]
            parts = text.split(sep)
            
            chunks = []
            for part in parts:
                if len(part.split()) <= max_size:
                    chunks.append(part)
                else:
                    chunks.extend(_split(part, sep_idx + 1))
            
            return [c for c in chunks if c.strip()]
        
        return _split(text, 0)
    
    @staticmethod
    def markdown_aware(text: str, max_size: int = 512) -> List[str]:
        """Chunk markdown respecting headers and structure."""
        # Split by headers
        header_pattern = r'^(#{1,6}\s+.+)$'
        sections = re.split(header_pattern, text, flags=re.MULTILINE)
        
        chunks = []
        current_header = ""
        
        for i, section in enumerate(sections):
            if re.match(header_pattern, section):
                current_header = section.strip()
            else:
                # Prepend header to each chunk from this section
                section_chunks = ChunkingStrategies.semantic_sentences(
                    section, max_size - len(current_header.split())
                )
                for chunk in section_chunks:
                    if chunk.strip():
                        chunks.append(f"{current_header}\n\n{chunk}" if current_header else chunk)
        
        return chunks


# Usage
text = """# Introduction
This is the introduction section with some content...

## Background  
Background information goes here with detailed explanation...

### Subsection
More detailed content in subsection..."""

chunks = ChunkingStrategies.markdown_aware(text, max_size=100)
```

### Hybrid Retrieval Implementation

```python
from rank_bm25 import BM25Okapi
import numpy as np

class HybridRetriever:
    def __init__(self, embedder, alpha: float = 0.5):
        self.embedder = embedder
        self.alpha = alpha  # Weight for dense vs sparse
        self.bm25 = None
        self.documents = []
        self.embeddings = None
    
    def index(self, documents: List[str]):
        """Build both dense and sparse indices."""
        self.documents = documents
        
        # Sparse index (BM25)
        tokenized = [doc.lower().split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized)
        
        # Dense index
        self.embeddings = self.embedder.encode(documents)
    
    def search(self, query: str, top_k: int = 10) -> List[tuple]:
        """Hybrid search with RRF fusion."""
        
        # Dense search
        query_emb = self.embedder.encode([query])[0]
        dense_scores = np.dot(self.embeddings, query_emb)
        dense_ranking = np.argsort(-dense_scores)
        
        # Sparse search (BM25)
        sparse_scores = self.bm25.get_scores(query.lower().split())
        sparse_ranking = np.argsort(-sparse_scores)
        
        # Reciprocal Rank Fusion
        k = 60  # RRF constant
        rrf_scores = {}
        
        for rank, doc_idx in enumerate(dense_ranking):
            rrf_scores[doc_idx] = rrf_scores.get(doc_idx, 0) + 1 / (k + rank + 1)
        
        for rank, doc_idx in enumerate(sparse_ranking):
            rrf_scores[doc_idx] = rrf_scores.get(doc_idx, 0) + 1 / (k + rank + 1)
        
        # Sort by RRF score
        sorted_docs = sorted(rrf_scores.items(), key=lambda x: x[1], reverse=True)
        
        return [
            (self.documents[idx], score, idx)
            for idx, score in sorted_docs[:top_k]
        ]
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: What is RAG and why use it instead of just using an LLM?**

**A:** RAG (Retrieval-Augmented Generation) combines information retrieval with LLM generation:

1. **Retrieve** relevant documents from a knowledge base
2. **Augment** the prompt with retrieved context
3. **Generate** response grounded in that context

Why use RAG over plain LLM:
- **Current information**: Access data beyond training cutoff
- **Reduce hallucinations**: Grounded in actual sources
- **Domain expertise**: Inject specialized knowledge without fine-tuning
- **Citations**: Can provide sources for claims
- **Cost-effective**: Cheaper than retraining for new knowledge
- **Privacy**: Keep sensitive data in controlled retrieval system

---

**Q2: What is chunking and why is it necessary?**

**A:** Chunking breaks documents into smaller pieces for indexing and retrieval.

**Why necessary**:
- Documents are often too long for context windows
- Embeddings work better on focused content
- Retrieval is more precise at chunk level
- Enables retrieval of relevant portions only

**Key considerations**:
- **Size**: 256-1024 tokens typical (balance precision vs context)
- **Overlap**: 10-20% prevents information loss at boundaries
- **Strategy**: Fixed, semantic, or structure-aware based on content type

Example: A 10-page document might become 20 chunks of ~500 tokens each with 50-token overlaps.

---

**Q3: Explain the difference between dense and sparse retrieval.**

**A:**

**Sparse retrieval** (BM25, TF-IDF):
- Uses word frequency statistics
- Exact keyword matching
- Fast, interpretable
- Misses synonyms and paraphrases
- Good for known terminology

**Dense retrieval** (embeddings):
- Uses neural embeddings
- Semantic similarity matching
- Catches meaning, not just words
- Can miss exact matches
- Better for natural language queries

**Best practice**: Hybrid approach combining both, using techniques like Reciprocal Rank Fusion (RRF) to merge results.

---

**Q4: What is a reranker and when should you use one?**

**A:** A reranker is a cross-encoder model that scores query-document pairs together for more accurate relevance assessment.

**How it differs from retrieval**:
- Retrieval: Separate encoding, fast but less accurate
- Reranking: Joint encoding, slow but more accurate

**When to use**:
- When retrieval returns many candidates
- When precision matters more than speed
- Complex queries needing deep understanding
- After initial fast retrieval to refine results

**Typical flow**: Retrieve top-100 with embeddings → Rerank to top-10 with cross-encoder

---

### 🟡 MEDIUM Level

**Q5: How do you choose chunk size and overlap?**

**A:** Chunk size and overlap selection:

**Chunk size factors**:
- **Content type**: Technical docs need larger chunks for context; Q&A needs smaller
- **Query type**: Specific questions → smaller chunks; broad topics → larger
- **Embedding model**: Some models have optimal input lengths
- **Context window**: Must fit multiple chunks in prompt

**Guidelines**:
| Content Type | Chunk Size | Overlap |
|--------------|------------|---------|
| Q&A/FAQ | 128-256 | 20 |
| Technical docs | 512-1024 | 50-100 |
| Legal/contracts | 256-512 | 50 |
| Narrative text | 512-768 | 100 |

**Overlap purpose**: Prevents losing information at chunk boundaries. Sentence-level overlap often better than token-level.

**Testing**: Create eval set, test different configurations, measure retrieval recall.

---

**Q6: Describe hybrid search and how to implement it.**

**A:** Hybrid search combines dense (semantic) and sparse (keyword) retrieval:

**Implementation approaches**:

1. **Parallel retrieval**: Run both, merge results
2. **Fusion methods**:
   - RRF (Reciprocal Rank Fusion): `score = Σ 1/(k + rank_i)`
   - Linear combination: `score = α × dense + (1-α) × sparse`
   - Learned fusion: Train model to combine scores

3. **Query routing**: Use query classifier to choose method

**Code sketch**:
```python
dense_results = vector_search(query, top_k=50)
sparse_results = bm25_search(query, top_k=50)
combined = reciprocal_rank_fusion(dense_results, sparse_results, k=60)
return combined[:10]
```

**When hybrid helps**:
- Mixed queries (some keyword-focused, some semantic)
- Domain with specific terminology
- When you can't predict query type

---

**Q7: How do you handle multi-document RAG with different sources?**

**A:** Multi-source RAG architecture:

**Indexing**:
- Store source metadata with each chunk
- Consider separate indices per source type
- Normalize embeddings if using different models

**Retrieval strategies**:
1. **Unified search**: Single index, post-filter by source
2. **Federated search**: Query each index, merge results
3. **Routed search**: Classify query, route to relevant index

**Source weighting**:
- Boost authoritative sources
- Time-decay for dated content
- User preference signals

**Context assembly**:
- Diversify sources in final context
- Include source attribution
- Handle conflicting information

**Example prompt addition**:
```
Sources are listed with confidence levels. 
If sources conflict, note the disagreement.
Prefer [Official Docs] over [Community Forums].
```

---

**Q8: Explain query expansion and query rewriting in RAG.**

**A:** Query expansion/rewriting improves retrieval by generating better queries:

**Query Expansion**:
- Add synonyms: "car" → "car automobile vehicle"
- Add related terms: "python" → "python programming language"
- Use LLM to generate variations

**Query Rewriting**:
- Fix typos and grammar
- Convert conversational to search-friendly
- "What's that thing called when..." → "term for [concept]"

**HyDE (Hypothetical Document Embeddings)**:
1. Generate hypothetical answer to query
2. Embed the hypothetical answer
3. Search for similar real documents

**Multi-query approach**:
```python
def multi_query_retrieve(query, llm, retriever, n_queries=3):
    # Generate query variants
    variants = llm.generate(f"Generate {n_queries} different ways to ask: {query}")
    
    # Retrieve for each
    all_results = []
    for q in [query] + variants:
        all_results.extend(retriever.search(q))
    
    # Dedupe and rank
    return dedupe_and_rank(all_results)
```

---

### 🔴 HARD Level

**Q9: Design a RAG system for a 10TB document corpus.**

**A:** Large-scale RAG architecture:

```
┌─────────────────────────────────────────────────────────────┐
│              10TB Document RAG System                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  INGESTION LAYER                                            │
│  ├── Distributed processing (Spark/Ray)                    │
│  ├── Parallel chunking workers                              │
│  ├── Batch embedding (GPU cluster)                         │
│  └── Incremental updates via change detection              │
│                                                              │
│  INDEX LAYER                                                │
│  ├── Sharded vector index (100+ shards)                    │
│  ├── Product quantization (PQ) for memory                  │
│  ├── Tiered storage: Hot (SSD) / Cold (HDD)               │
│  ├── Metadata in distributed DB (Cassandra/Elasticsearch) │
│  └── Full-text index (Elasticsearch) for hybrid           │
│                                                              │
│  RETRIEVAL LAYER                                            │
│  ├── Query router (classify and route)                     │
│  ├── Parallel shard search                                 │
│  ├── Result merging and deduplication                      │
│  ├── Two-stage: fast recall → GPU reranker                 │
│  └── Caching layer (Redis) for frequent queries           │
│                                                              │
│  GENERATION LAYER                                           │
│  ├── Context compression for long results                  │
│  ├── Multi-turn context management                         │
│  └── Streaming response                                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key optimizations**:
- **Quantization**: Reduce 1536-dim float32 to 64-byte PQ codes
- **Sharding**: Partition by document type, date, or hash
- **Caching**: Cache embeddings, frequent query results
- **Pre-computation**: Pre-compute cluster centroids for faster search
- **Hierarchical**: Search summary index first, then detail

---

**Q10: How do you evaluate and improve a RAG system?**

**A:** RAG evaluation framework:

**Component metrics**:

| Component | Metrics | Target |
|-----------|---------|--------|
| Retrieval | Recall@K, MRR, NDCG | Recall@5 > 0.9 |
| Ranking | Precision@K, MAP | Precision@3 > 0.8 |
| Generation | Faithfulness, Relevance | Faithfulness > 0.95 |
| End-to-end | Answer accuracy, User satisfaction | Accuracy > 0.85 |

**Evaluation pipeline**:
```
1. Create golden test set (query, relevant docs, expected answer)
2. Run retrieval, measure recall/precision
3. Run full pipeline, measure answer quality
4. Use LLM-as-judge for faithfulness/relevance
5. A/B test in production
```

**Improvement strategies**:
- **Low retrieval recall**: Better chunking, query expansion, hybrid search
- **High recall but low precision**: Add reranker, tune similarity threshold
- **Good retrieval but poor answers**: Improve prompt, add citations requirement
- **Hallucinations**: Stricter grounding prompt, verify claims against sources

---

**Q11: Design a RAG system that handles structured and unstructured data.**

**A:** Multi-modal RAG architecture:

```mermaid
graph TB
    subgraph "Data Types"
        U[Unstructured: PDFs, Docs]
        S[Structured: SQL Tables]
        SS[Semi-structured: JSON, XML]
    end
    
    subgraph "Processing"
        U --> UC[Text Extraction + Chunking]
        S --> SC[Schema + Sample Rows]
        SS --> SSC[Parse + Flatten]
        
        UC --> E1[Embed Chunks]
        SC --> E2[Embed Descriptions]
        SSC --> E3[Embed Content]
    end
    
    subgraph "Indices"
        E1 --> VI[Vector Index]
        E2 --> MI[Metadata Index]
        E3 --> VI
    end
    
    subgraph "Query Routing"
        Q[Query] --> QC{Query Classifier}
        QC -->|Text| VR[Vector Retrieval]
        QC -->|Data| SQL[SQL Generation]
        QC -->|Mixed| H[Hybrid]
    end
    
    subgraph "Response"
        VR --> AG[Answer Generator]
        SQL --> AG
        H --> AG
        AG --> R[Response]
    end
```

**Key components**:
1. **Query classifier**: Determine if query needs text retrieval, SQL, or both
2. **Schema embeddings**: Embed table/column descriptions for schema selection
3. **Text-to-SQL**: For structured data queries
4. **Hybrid retrieval**: Combine evidence from multiple sources
5. **Answer synthesis**: Integrate different data types coherently

---

### 🏗️ ARCHITECT Level

**Q12: Design a real-time RAG system that updates within seconds of document changes.**

**A:** Real-time RAG architecture:

```
┌─────────────────────────────────────────────────────────────┐
│              Real-Time RAG Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  CHANGE DETECTION                                           │
│  ├── File system watchers                                  │
│  ├── Database CDC (Change Data Capture)                    │
│  ├── Webhook receivers                                      │
│  └── Pub/Sub listeners                                      │
│                           │                                  │
│                           ▼                                  │
│  STREAMING PIPELINE (Kafka/Kinesis)                         │
│  ├── Document queue                                         │
│  ├── At-least-once delivery                                │
│  └── Ordering by document ID                               │
│                           │                                  │
│                           ▼                                  │
│  PROCESSING (Flink/Spark Streaming)                         │
│  ├── Incremental chunking (diff-aware)                     │
│  ├── Embedding service (GPU pool)                          │
│  └── Chunk versioning                                       │
│                           │                                  │
│                           ▼                                  │
│  INDEX UPDATES                                              │
│  ├── Optimistic locking per chunk                          │
│  ├── Soft deletes (tombstones)                             │
│  ├── Background compaction                                  │
│  └── Read-your-writes consistency                          │
│                           │                                  │
│                           ▼                                  │
│  CACHE INVALIDATION                                         │
│  ├── Query result cache invalidation                       │
│  ├── Embedding cache updates                               │
│  └── Client notification (WebSocket)                       │
│                                                              │
│  SLA: Document change → queryable in < 5 seconds           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key challenges & solutions**:
- **Consistency**: Version vectors per chunk, read-after-write for same session
- **Latency**: Prioritize processing queue, fast path for small changes
- **Ordering**: Process changes in document order to avoid conflicts
- **Rollback**: Keep N previous versions for quick revert

---

**Q13: How would you architect a multi-tenant RAG platform?**

**A:** Multi-tenant RAG platform:

```
┌─────────────────────────────────────────────────────────────┐
│              Multi-Tenant RAG Platform                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TENANT ISOLATION                                           │
│  ├── Option 1: Separate collections per tenant             │
│  ├── Option 2: Shared collection with tenant_id filter     │
│  ├── Option 3: Separate clusters for enterprise tier       │
│  └── Encryption: Per-tenant keys                           │
│                                                              │
│  RESOURCE MANAGEMENT                                        │
│  ├── Quota management (docs, queries, storage)             │
│  ├── Rate limiting per tenant                              │
│  ├── Priority queues (tier-based)                          │
│  └── Cost attribution and chargeback                       │
│                                                              │
│  DATA PLANE                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   API Gateway                        │   │
│  │  Auth → Tenant Resolution → Rate Limit → Route      │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│           ┌───────────────┼───────────────┐                 │
│           ▼               ▼               ▼                 │
│      [Indexing]      [Retrieval]      [Generation]         │
│      Workers         Services         LLM Pool             │
│           │               │               │                 │
│           └───────────────┼───────────────┘                 │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Shared Vector Store                     │   │
│  │  [Tenant A] [Tenant B] [Tenant C] ... [Tenant N]   │   │
│  │  Filtered queries ensure tenant isolation           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  CONTROL PLANE                                              │
│  ├── Tenant provisioning                                   │
│  ├── Configuration management                              │
│  ├── Usage analytics                                       │
│  ├── Billing integration                                   │
│  └── Admin dashboards                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key considerations**:
- **Noisy neighbor**: Prevent one tenant from affecting others
- **Data leakage**: Strict query filtering, audit logs
- **Customization**: Per-tenant prompts, models, settings
- **Compliance**: Data residency, GDPR, industry requirements
- **Scaling**: Auto-scale based on tenant activity patterns
