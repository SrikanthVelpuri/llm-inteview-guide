# 02. Embeddings & Vector Similarity

## 🧠 Core Intuition

**What are embeddings?**
Embeddings are dense numerical representations that capture semantic meaning. Think of them as coordinates in a "meaning space" where similar concepts are located near each other.

**Why do they matter?**
- Enable semantic search (find similar meanings, not just keywords)
- Foundation for RAG systems
- Power recommendation systems
- Allow mathematical operations on meaning

---

## 📊 Embedding Concept Visualization

```mermaid
graph TB
    subgraph "High-Dimensional Space (simplified to 2D)"
        direction TB
        K[King] 
        Q[Queen]
        M[Man]
        W[Woman]
        
        K -.->|"- Man + Woman"| Q
    end
    
    subgraph "Word Relationships"
        R1["king - man + woman ≈ queen"]
        R2["paris - france + italy ≈ rome"]
    end
```

---

## 🔄 Embedding Pipeline

```mermaid
flowchart LR
    subgraph Input
        A[Raw Text] --> B[Tokenization]
    end
    
    subgraph Model
        B --> C[Token Embeddings]
        C --> D[Transformer Layers]
        D --> E[Pooling Strategy]
    end
    
    subgraph Output
        E --> F[Dense Vector]
        F --> G["[0.12, -0.45, 0.78, ...]"]
    end
    
    style A fill:#ffecb3
    style G fill:#c8e6c9
```

---

## 📐 Distance Metrics Deep Dive

### Metric Comparison

```mermaid
graph TB
    subgraph Cosine["Cosine Similarity"]
        C1["Measures angle between vectors"]
        C2["Range: -1 to 1"]
        C3["Ignores magnitude"]
        C4["Best for: text similarity"]
    end
    
    subgraph Euclidean["Euclidean Distance"]
        E1["Straight-line distance"]
        E2["Range: 0 to ∞"]
        E3["Sensitive to magnitude"]
        E4["Best for: dense clusters"]
    end
    
    subgraph DotProduct["Dot Product"]
        D1["Sum of element products"]
        D2["Range: -∞ to ∞"]
        D3["Combines angle + magnitude"]
        D4["Best for: normalized vectors"]
    end
```

### When to Use Each Metric

| Metric | Formula | Best For | Avoid When |
|--------|---------|----------|------------|
| **Cosine** | `cos(θ) = A·B / (‖A‖‖B‖)` | Semantic similarity, text | Magnitude matters |
| **Euclidean** | `√Σ(aᵢ-bᵢ)²` | Clustering, anomaly detection | High dimensions |
| **Dot Product** | `Σ(aᵢ×bᵢ)` | Pre-normalized vectors, speed | Non-normalized data |
| **Manhattan** | `Σ|aᵢ-bᵢ|` | Sparse data, grid-like spaces | Continuous similarity |

---

## 🏗️ Embedding Model Architecture

```mermaid
flowchart TB
    subgraph "Embedding Model Types"
        direction TB
        
        subgraph Symmetric["Symmetric Models"]
            S1["Same model for query & document"]
            S2["Example: sentence-transformers"]
            S3["Good for: similar length texts"]
        end
        
        subgraph Asymmetric["Asymmetric Models"]
            A1["Different encoding for Q vs D"]
            A2["Example: ColBERT, E5"]
            A3["Good for: short query, long doc"]
        end
    end
    
    subgraph "Pooling Strategies"
        P1["[CLS] Token"]
        P2["Mean Pooling"]
        P3["Max Pooling"]
        P4["Attention Pooling"]
    end
    
    Symmetric --> P1
    Symmetric --> P2
    Asymmetric --> P3
    Asymmetric --> P4
```

---

## 📊 Popular Embedding Models

```mermaid
graph LR
    subgraph OpenAI
        OA1["text-embedding-3-small<br/>1536 dims, $0.02/1M"]
        OA2["text-embedding-3-large<br/>3072 dims, $0.13/1M"]
    end
    
    subgraph OpenSource["Open Source"]
        OS1["E5-large-v2<br/>1024 dims, Free"]
        OS2["BGE-large<br/>1024 dims, Free"]
        OS3["GTE-large<br/>1024 dims, Free"]
    end
    
    subgraph Specialized
        SP1["CodeBERT<br/>Code embeddings"]
        SP2["PubMedBERT<br/>Medical texts"]
    end
```

### Model Comparison Table

| Model | Dimensions | MTEB Score | Speed | Cost |
|-------|------------|------------|-------|------|
| **text-embedding-3-large** | 3072 | ~64% | Fast | $0.13/1M |
| **text-embedding-3-small** | 1536 | ~62% | Fastest | $0.02/1M |
| **E5-large-v2** | 1024 | ~63% | Medium | Free |
| **BGE-large-en** | 1024 | ~64% | Medium | Free |
| **all-MiniLM-L6-v2** | 384 | ~56% | Fastest | Free |

---

## 🔍 Vector Search Architecture

```mermaid
flowchart TB
    subgraph Indexing["Indexing Phase"]
        I1[Documents] --> I2[Chunking]
        I2 --> I3[Embedding Model]
        I3 --> I4[Vectors]
        I4 --> I5[Vector Index]
    end
    
    subgraph Query["Query Phase"]
        Q1[User Query] --> Q2[Embedding Model]
        Q2 --> Q3[Query Vector]
        Q3 --> Q4[ANN Search]
        I5 --> Q4
        Q4 --> Q5[Top-K Results]
    end
    
    subgraph "Index Types"
        IT1["HNSW<br/>Best accuracy"]
        IT2["IVF<br/>Good balance"]
        IT3["PQ<br/>Memory efficient"]
    end
    
    style I5 fill:#e1f5fe
    style Q5 fill:#c8e6c9
```

---

## 🗄️ Vector Database Comparison

```mermaid
graph TB
    subgraph Managed["Managed Services"]
        M1["Pinecone<br/>Fully managed, easy scaling"]
        M2["Weaviate Cloud<br/>GraphQL, hybrid search"]
        M3["Qdrant Cloud<br/>Rust, filtering"]
    end
    
    subgraph SelfHosted["Self-Hosted"]
        S1["Milvus<br/>Enterprise, distributed"]
        S2["Qdrant<br/>Lightweight, fast"]
        S3["Chroma<br/>Simple, dev-friendly"]
        S4["pgvector<br/>PostgreSQL extension"]
    end
    
    subgraph Embedded
        E1["FAISS<br/>Meta, local search"]
        E2["Annoy<br/>Spotify, read-heavy"]
        E3["HNSWlib<br/>Pure HNSW"]
    end
```

---

## 💻 Code Examples

### Basic Embedding & Similarity

```python
from sentence_transformers import SentenceTransformer
import numpy as np

# Load model
model = SentenceTransformer('all-MiniLM-L6-v2')

# Generate embeddings
texts = [
    "The cat sat on the mat",
    "A feline rested on the rug",
    "Python is a programming language"
]
embeddings = model.encode(texts)

# Cosine similarity function
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

# Compare similarities
print(f"Cat vs Feline: {cosine_similarity(embeddings[0], embeddings[1]):.3f}")  # ~0.78
print(f"Cat vs Python: {cosine_similarity(embeddings[0], embeddings[2]):.3f}")  # ~0.12
```

### Production Vector Search

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

# Initialize client
client = QdrantClient(host="localhost", port=6333)

# Create collection
client.create_collection(
    collection_name="documents",
    vectors_config=VectorParams(
        size=384,  # Dimension of your embeddings
        distance=Distance.COSINE
    )
)

# Index documents
points = [
    PointStruct(
        id=i,
        vector=embedding.tolist(),
        payload={"text": text, "metadata": {"source": "doc1"}}
    )
    for i, (embedding, text) in enumerate(zip(embeddings, texts))
]
client.upsert(collection_name="documents", points=points)

# Search
query_embedding = model.encode("What did the cat do?")
results = client.search(
    collection_name="documents",
    query_vector=query_embedding.tolist(),
    limit=3
)
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: What are embeddings and why are they useful?**

**A:** Embeddings are dense vector representations of data (text, images, etc.) that capture semantic meaning in numerical form. Useful because:
- Enable semantic similarity comparisons (similar meanings = close vectors)
- Allow mathematical operations on concepts
- Reduce dimensionality while preserving relationships
- Power search, recommendations, and RAG systems
- Transfer knowledge across tasks via pre-trained embeddings

---

**Q2: Explain cosine similarity vs euclidean distance.**

**A:** 
- **Cosine similarity** measures the angle between vectors, ignoring magnitude. Value ranges -1 to 1 (1 = identical direction). Best for comparing text where meaning matters more than length.

- **Euclidean distance** measures straight-line distance in space. Value ranges 0 to ∞ (0 = identical). Sensitive to vector magnitude, better for dense clusters.

Example: Two documents with same content but different lengths have high cosine similarity but different euclidean distances.

---

**Q3: What is the difference between sparse and dense embeddings?**

**A:** 
- **Sparse embeddings** (e.g., TF-IDF, BM25): Most values are zero, high dimensionality (vocab size), explicit keyword matching, interpretable but miss semantics.

- **Dense embeddings** (e.g., BERT, sentence-transformers): All values non-zero, lower dimensionality (384-3072), capture semantic meaning, learned from data.

Dense is better for semantic search; sparse is better for exact keyword matching. Hybrid approaches combine both.

---

**Q4: What's the purpose of pooling in embedding models?**

**A:** Pooling aggregates token-level representations into a single fixed-size vector for the whole input:
- **[CLS] pooling**: Use special classification token's embedding
- **Mean pooling**: Average all token embeddings (usually best)
- **Max pooling**: Take maximum value per dimension
- **Attention pooling**: Learned weighted combination

Without pooling, you'd have variable-length outputs based on input length, making comparison impossible.

---

### 🟡 MEDIUM Level

**Q5: How do you choose the right embedding model for a project?**

**A:** Selection criteria:

1. **Task type**: Semantic similarity (symmetric), Q&A retrieval (asymmetric), code search (specialized)

2. **Performance vs cost**: Check MTEB benchmark scores, API costs, latency requirements

3. **Dimension size**: Higher dims = better quality but more storage/compute. 384 for light use, 1024-3072 for production.

4. **Domain**: General models vs domain-specific (legal, medical, code)

5. **Infrastructure**: Cloud API vs self-hosted, privacy requirements

6. **Language**: Multilingual needs may require specific models

Recommendation: Start with `text-embedding-3-small` or `all-MiniLM-L6-v2` for prototyping, upgrade based on evaluation metrics.

---

**Q6: Explain HNSW indexing and why it's popular for vector search.**

**A:** HNSW (Hierarchical Navigable Small World) is an approximate nearest neighbor algorithm:

**How it works**:
- Builds multi-layer graph where each layer is a "small world" network
- Top layers have long-range connections for fast navigation
- Bottom layers have local connections for accuracy
- Search starts at top, descends through layers

**Why popular**:
- Best accuracy/speed tradeoff for most use cases
- No training required (unlike IVF)
- Incremental insertions supported
- Logarithmic search complexity
- Well-supported in all major vector DBs

**Trade-offs**:
- Higher memory usage than quantized indices
- Build time can be slow for large datasets
- Parameter tuning (M, ef) affects performance

---

**Q7: How would you handle embedding drift in production?**

**A:** Embedding drift occurs when query patterns change or you update the embedding model:

**Detection**:
- Monitor similarity score distributions over time
- Track retrieval quality metrics (precision, recall)
- A/B test retrieval results

**Mitigation strategies**:
1. **Version embeddings**: Store with model version, enable rollback
2. **Gradual migration**: Dual-write during model transitions
3. **Re-index strategy**: Schedule periodic full re-indexing
4. **Compatibility layers**: Project old embeddings to new space
5. **Hybrid retrieval**: Combine multiple embedding versions

**Prevention**:
- Lock embedding model version per index
- Document model provenance
- Automated quality monitoring alerts

---

**Q8: What's the difference between symmetric and asymmetric embedding models?**

**A:** 

**Symmetric models** (e.g., sentence-transformers):
- Same encoder for queries and documents
- Best when query and document are similar in nature/length
- Example: Finding similar sentences, semantic deduplication

**Asymmetric models** (e.g., E5, GTR):
- Different encoding strategies for queries vs documents
- Query encoder optimized for short questions
- Document encoder handles longer passages
- Better for Q&A retrieval where query << document length

**Practical choice**:
- Similar-length comparisons → Symmetric
- Short query, long document → Asymmetric
- Code search → Asymmetric (natural language query, code document)

---

### 🔴 HARD Level

**Q9: Design a multi-modal embedding system for text + images.**

**A:** Architecture:

```
Multi-Modal Embedding System
├── Input Processing
│   ├── Text Pipeline
│   │   ├── Tokenization
│   │   └── Text Encoder (CLIP text / E5)
│   └── Image Pipeline
│       ├── Preprocessing (resize, normalize)
│       └── Vision Encoder (CLIP ViT / SigLIP)
│
├── Fusion Layer
│   ├── Contrastive alignment (shared space)
│   ├── Cross-attention (if needed)
│   └── Projection heads (dimension matching)
│
├── Vector Storage
│   ├── Unified index (if aligned)
│   └── Separate indices + late fusion
│
└── Search Strategies
    ├── Text-to-text
    ├── Image-to-image
    ├── Text-to-image (cross-modal)
    └── Hybrid (multi-modal query)
```

Key decisions:
1. **Aligned vs separate spaces**: CLIP provides aligned space; custom models may need separate
2. **Dimension handling**: Project to common dimension or use adapter layers
3. **Search strategy**: Early fusion (combine before search) vs late fusion (search separately, merge results)
4. **Training**: Pre-trained CLIP vs fine-tuned on domain data

---

**Q10: How would you optimize embedding search for 1 billion vectors?**

**A:** Billion-scale optimization strategy:

**Index optimization**:
- Use IVF-PQ (Inverted File with Product Quantization)
- Reduce vectors to 32-64 bytes via PQ
- Partition into ~10K-100K clusters
- Search subset of clusters (nprobe tuning)

**Infrastructure**:
- Distributed index across multiple shards
- GPU acceleration for search (FAISS-GPU)
- Memory-map indices for cold data
- Tiered storage: hot (SSD) / warm (HDD)

**Query optimization**:
- Pre-filter using metadata before vector search
- Two-stage: fast approximate → precise re-rank
- Caching frequent queries and results
- Batch queries for throughput

**Architecture**:
```
Query → Pre-filter → Shard Router → Parallel Search → Merge → Re-rank → Results
                           │
                    [Shard 1] [Shard 2] ... [Shard N]
```

**Trade-offs**:
- Recall vs latency (tune nprobe, search params)
- Memory vs accuracy (quantization level)
- Freshness vs consistency (eventual vs strong)

---

**Q11: Explain quantization techniques for embedding vectors.**

**A:** Vector quantization reduces storage and speeds up search:

**Scalar Quantization (SQ)**:
- Reduce float32 → int8 per dimension
- 4x compression, minimal accuracy loss
- Simple implementation

**Product Quantization (PQ)**:
- Split vector into subvectors
- Cluster each subvector independently
- Store cluster IDs instead of values
- 32x-64x compression possible
- Requires training codebooks

**Binary Quantization**:
- Convert to binary codes (sign of each dimension)
- Use Hamming distance for search
- Extreme compression but accuracy loss
- Good for initial filtering

**Matryoshka Representations**:
- Train model to be useful at multiple dimensions
- Truncate embedding to desired size at runtime
- Flexibility without retraining

**Selection guide**:
- Prototype: No quantization
- Medium scale (10M): SQ8
- Large scale (100M+): IVF-PQ
- Massive scale (1B+): IVF-PQ + GPU

---

### 🏗️ ARCHITECT Level

**Q12: Design a globally distributed embedding search system with sub-100ms latency.**

**A:** Global low-latency architecture:

```
┌─────────────────────────────────────────────────────────────┐
│              Global Embedding Search Architecture            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    Edge Layer                          │ │
│  │  [CDN Edge] → [Regional Cache] → [Query Router]       │ │
│  └────────────────────────────────────────────────────────┘ │
│                           │                                  │
│           ┌───────────────┼───────────────┐                 │
│           ▼               ▼               ▼                 │
│      ┌─────────┐    ┌─────────┐    ┌─────────┐            │
│      │ US-West │    │ EU-West │    │ AP-East │            │
│      │ Region  │    │ Region  │    │ Region  │            │
│      └────┬────┘    └────┬────┘    └────┬────┘            │
│           │              │              │                   │
│     ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐          │
│     │ GPU Nodes │  │ GPU Nodes │  │ GPU Nodes │          │
│     │ + Index   │  │ + Index   │  │ + Index   │          │
│     └───────────┘  └───────────┘  └───────────┘          │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Background Sync Layer                      │ │
│  │  [Kafka] → [Index Builder] → [Regional Push]           │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Latency budget breakdown** (100ms total):
- Edge routing: 5ms
- Network to region: 20-40ms
- Embedding generation: 10-20ms (cached model)
- Vector search: 10-20ms (GPU)
- Result assembly: 5-10ms

**Key strategies**:
1. **Geo-routing**: Direct to nearest region
2. **Full replication**: Each region has complete index
3. **GPU acceleration**: FAISS-GPU for search
4. **Aggressive caching**: Common queries, embeddings
5. **Async replication**: Eventually consistent across regions
6. **Edge embedding**: Pre-compute embeddings at edge for common queries

---

**Q13: How would you evaluate and maintain embedding quality in production?**

**A:** Comprehensive embedding quality system:

**Offline evaluation**:
- MTEB benchmark suite for general quality
- Domain-specific test sets (labeled relevance pairs)
- Retrieval metrics: NDCG@K, MRR, Recall@K
- Clustering quality: Silhouette score

**Online evaluation**:
- Click-through rates on search results
- User feedback signals (thumbs up/down)
- A/B testing new models vs baseline
- Downstream task performance (RAG answer quality)

**Monitoring pipeline**:
```
Queries → Sample 1% → Compute Metrics → Alert on Drift
                           │
                    ┌──────┴──────┐
                    ▼             ▼
            [Similarity     [Result
             Distribution]   Diversity]
```

**Maintenance practices**:
- Quarterly model evaluation against new benchmarks
- Continuous collection of relevance labels
- Automated regression testing on releases
- Shadow deployment of new models
- Rollback procedures for quality drops

**Quality metrics dashboard**:
- Average similarity scores over time
- Query coverage (% returning good results)
- Latency percentiles
- Error rates by query type
