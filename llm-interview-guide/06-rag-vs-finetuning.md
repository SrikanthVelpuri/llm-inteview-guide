# 06. When to Use RAG vs Fine-tuning vs Both

## 🧠 Core Intuition

**The fundamental question**: How do I give my LLM domain-specific knowledge?

**RAG**: Fetch relevant information at query time
**Fine-tuning**: Bake knowledge into model weights
**Hybrid**: Combine both approaches

**The key insight**: RAG handles *knowledge*, fine-tuning handles *behavior*

---

## 📊 Decision Framework

```mermaid
flowchart TB
    Start[Need domain-specific LLM?] --> Q1{Knowledge or behavior?}
    
    Q1 -->|Knowledge| Q2{How often does it change?}
    Q1 -->|Behavior| Q3{How specialized?}
    Q1 -->|Both| Hybrid[Hybrid Approach]
    
    Q2 -->|Frequently| RAG1[RAG]
    Q2 -->|Rarely| Q4{Size of knowledge base?}
    
    Q4 -->|Small < 10MB| FT1[Consider Fine-tuning]
    Q4 -->|Large| RAG2[RAG]
    
    Q3 -->|Moderate| Prompt[Prompt Engineering]
    Q3 -->|Highly specialized| FT2[Fine-tuning]
    
    style RAG1 fill:#e3f2fd
    style RAG2 fill:#e3f2fd
    style FT1 fill:#fff9c4
    style FT2 fill:#fff9c4
    style Hybrid fill:#c8e6c9
```

---

## 🔄 Comparison Matrix

```mermaid
graph TB
    subgraph RAG["RAG Strengths"]
        R1[Real-time knowledge updates]
        R2[Citations & transparency]
        R3[No training required]
        R4[Works with any LLM]
        R5[Cost-effective for large KB]
    end
    
    subgraph FT["Fine-tuning Strengths"]
        F1[Consistent behavior/style]
        F2[No retrieval latency]
        F3[Handles implicit knowledge]
        F4[Better for format/tone]
        F5[Smaller runtime footprint]
    end
    
    subgraph Hybrid["Hybrid Benefits"]
        H1[Best of both worlds]
        H2[Behavior + Knowledge]
        H3[Most flexible]
    end
```

---

## 📋 Detailed Comparison Table

| Factor | RAG | Fine-tuning | Hybrid |
|--------|-----|-------------|--------|
| **Knowledge freshness** | ✅ Real-time | ❌ Stale | ✅ Real-time |
| **Behavioral changes** | ❌ Limited | ✅ Deep | ✅ Deep |
| **Setup cost** | Low | High | High |
| **Runtime latency** | Higher | Lower | Medium |
| **Transparency** | ✅ Citations | ❌ Black box | ✅ Citations |
| **Data requirements** | Documents | Q&A pairs | Both |
| **Maintenance** | Index updates | Retraining | Both |
| **Hallucination control** | ✅ Grounded | ❌ Can hallucinate | ✅ Grounded |
| **Scaling knowledge** | ✅ Easy | ❌ Hard | ✅ Easy |

---

## 🎯 Use Case Decision Tree

```mermaid
flowchart TB
    UC[Use Case] --> UC1{Customer Support Bot}
    UC --> UC2{Legal Document Analysis}
    UC --> UC3{Code Completion}
    UC --> UC4{Medical Diagnosis}
    UC --> UC5{Creative Writing}
    
    UC1 --> |Product FAQ| RAG1[RAG: FAQ database]
    UC1 --> |Brand voice| FT1[+ Fine-tune for tone]
    
    UC2 --> |Case law lookup| RAG2[RAG: Legal database]
    UC2 --> |Legal reasoning| FT2[Fine-tune for analysis]
    
    UC3 --> |Company codebase| RAG3[RAG: Code search]
    UC3 --> |Coding style| FT3[Fine-tune on internal code]
    
    UC4 --> |Medical literature| RAG4[RAG: PubMed]
    UC4 --> |Diagnosis patterns| FT4[Fine-tune on cases]
    
    UC5 --> |Reference material| RAG5[RAG optional]
    UC5 --> |Unique style| FT5[Fine-tune on examples]
    
    style RAG1 fill:#e3f2fd
    style RAG2 fill:#e3f2fd
    style RAG3 fill:#e3f2fd
    style RAG4 fill:#e3f2fd
    style FT1 fill:#fff9c4
    style FT2 fill:#fff9c4
    style FT3 fill:#fff9c4
    style FT4 fill:#fff9c4
    style FT5 fill:#fff9c4
```

---

## 📈 When to Use Each Approach

### Use RAG When:

```mermaid
graph LR
    subgraph RAG_Best["RAG is Best For"]
        A[Knowledge changes frequently]
        B[Need citations/sources]
        C[Large knowledge base]
        D[Quick deployment needed]
        E[Privacy: keep data separate]
        F[Multiple knowledge sources]
    end
```

**Examples**:
- Customer support with product documentation
- Research assistant with paper database
- Internal wiki Q&A system
- News summarization
- Financial report analysis

### Use Fine-tuning When:

```mermaid
graph LR
    subgraph FT_Best["Fine-tuning is Best For"]
        A[Specific output format]
        B[Consistent style/tone]
        C[Domain-specific language]
        D[Implicit knowledge patterns]
        E[Low latency critical]
        F[Offline deployment]
    end
```

**Examples**:
- Brand voice consistency
- Medical terminology handling
- Legal document drafting
- Code in specific framework
- Specialized classification tasks

### Use Hybrid When:

```mermaid
graph LR
    subgraph Hybrid_Best["Hybrid is Best For"]
        A[Need both knowledge + behavior]
        B[Complex domain expertise]
        C[Production quality systems]
        D[Evolving knowledge + fixed style]
    end
```

**Examples**:
- Enterprise chatbot (brand voice + product knowledge)
- Medical assistant (clinical reasoning + latest research)
- Legal assistant (legal style + case database)
- Technical support (expert behavior + documentation)

---

## 🏗️ Implementation Architectures

### RAG Architecture

```mermaid
flowchart LR
    subgraph Indexing
        D[Documents] --> C[Chunking]
        C --> E[Embedding]
        E --> V[(Vector DB)]
    end
    
    subgraph Query
        Q[Query] --> QE[Query Embed]
        QE --> R[Retrieve]
        V --> R
        R --> P[Prompt + Context]
        P --> LLM[Base LLM]
        LLM --> A[Answer]
    end
    
    style V fill:#e3f2fd
    style A fill:#c8e6c9
```

### Fine-tuning Architecture

```mermaid
flowchart LR
    subgraph Training
        D[Training Data] --> P[Prepare Pairs]
        P --> T[Training Loop]
        BM[Base Model] --> T
        T --> FM[Fine-tuned Model]
    end
    
    subgraph Inference
        Q[Query] --> FM
        FM --> A[Answer]
    end
    
    style FM fill:#fff9c4
    style A fill:#c8e6c9
```

### Hybrid Architecture

```mermaid
flowchart TB
    subgraph "Hybrid System"
        Q[Query] --> QP[Query Processing]
        
        subgraph RAG_Path
            QP --> QE[Query Embed]
            QE --> R[Retrieve]
            V[(Vector DB)] --> R
            R --> CTX[Context]
        end
        
        subgraph FT_Path
            QP --> FTM[Fine-tuned Model]
        end
        
        CTX --> FTM
        FTM --> A[Answer with style + knowledge]
    end
    
    style V fill:#e3f2fd
    style FTM fill:#fff9c4
    style A fill:#c8e6c9
```

---

## 💰 Cost Comparison

```mermaid
graph TB
    subgraph "Cost Factors"
        subgraph RAG_Cost["RAG Costs"]
            RC1[Vector DB hosting]
            RC2[Embedding API calls]
            RC3[Longer prompts = more tokens]
            RC4[Index maintenance]
        end
        
        subgraph FT_Cost["Fine-tuning Costs"]
            FC1[Training compute]
            FC2[Model hosting]
            FC3[Data preparation]
            FC4[Retraining cycles]
        end
    end
```

### Cost Analysis Table

| Scenario | RAG Cost | Fine-tuning Cost | Winner |
|----------|----------|------------------|--------|
| 1M queries/month, 1GB docs | ~$500-1000 | ~$200-500 | Fine-tuning |
| 1M queries/month, 100GB docs | ~$2000-5000 | ~$5000+ | RAG |
| Frequent knowledge updates | Lower (index only) | Higher (retrain) | RAG |
| Latency-critical | Higher | Lower | Fine-tuning |
| Quick iteration | Lower | Higher | RAG |

---

## 💻 Code Examples

### RAG Implementation

```python
class RAGSystem:
    def __init__(self, embedder, vector_db, llm):
        self.embedder = embedder
        self.db = vector_db
        self.llm = llm
    
    def index(self, documents):
        """Index documents for retrieval."""
        for doc in documents:
            chunks = self.chunk(doc)
            embeddings = self.embedder.encode(chunks)
            self.db.upsert(chunks, embeddings, doc.metadata)
    
    def query(self, question: str, k: int = 5) -> str:
        """RAG query pipeline."""
        # Retrieve
        query_emb = self.embedder.encode([question])[0]
        relevant_chunks = self.db.search(query_emb, k=k)
        
        # Generate
        context = "\n".join([c.text for c in relevant_chunks])
        prompt = f"""Answer based on the context below.
        
Context:
{context}

Question: {question}
Answer:"""
        
        return self.llm.complete(prompt)
```

### Fine-tuning Implementation

```python
from transformers import AutoModelForCausalLM, TrainingArguments
from peft import LoraConfig, get_peft_model

def fine_tune(base_model_name: str, training_data: list, output_dir: str):
    """Fine-tune a model with LoRA."""
    
    # Load base model
    model = AutoModelForCausalLM.from_pretrained(base_model_name)
    
    # Configure LoRA
    lora_config = LoraConfig(
        r=8,
        lora_alpha=32,
        target_modules=["q_proj", "v_proj"],
        lora_dropout=0.1,
        task_type="CAUSAL_LM"
    )
    model = get_peft_model(model, lora_config)
    
    # Prepare training data
    # training_data = [{"input": "...", "output": "..."}, ...]
    dataset = prepare_dataset(training_data)
    
    # Train
    training_args = TrainingArguments(
        output_dir=output_dir,
        num_train_epochs=3,
        per_device_train_batch_size=4,
        learning_rate=2e-4,
        save_steps=100,
    )
    
    trainer = Trainer(model=model, args=training_args, train_dataset=dataset)
    trainer.train()
    
    return model
```

### Hybrid Implementation

```python
class HybridSystem:
    def __init__(self, rag_system, fine_tuned_llm):
        self.rag = rag_system
        self.llm = fine_tuned_llm  # Fine-tuned for style/behavior
    
    def query(self, question: str, k: int = 5) -> str:
        """Hybrid: RAG retrieval + fine-tuned generation."""
        
        # Use RAG for retrieval
        query_emb = self.rag.embedder.encode([question])[0]
        relevant_chunks = self.rag.db.search(query_emb, k=k)
        context = "\n".join([c.text for c in relevant_chunks])
        
        # Use fine-tuned model for generation
        # The fine-tuned model knows the style/format
        prompt = f"""Context:
{context}

Question: {question}
Answer:"""
        
        # Fine-tuned model generates with learned style
        return self.llm.complete(prompt)
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: What is the main difference between RAG and fine-tuning?**

**A:** The fundamental difference:

**RAG** (Retrieval-Augmented Generation):
- Retrieves relevant information at query time
- Knowledge lives in external database
- Can update without retraining
- Adds latency for retrieval step

**Fine-tuning**:
- Encodes knowledge/behavior into model weights
- Requires training on examples
- Knowledge is "baked in"
- No retrieval latency

**Key insight**: RAG is for *knowledge* (facts, documents), fine-tuning is for *behavior* (style, format, reasoning patterns).

---

**Q2: When would you choose RAG over fine-tuning?**

**A:** Choose RAG when:

1. **Knowledge changes frequently**: Product updates, news, research
2. **Need citations**: Must show source of information
3. **Large knowledge base**: Too much to fit in model weights
4. **Quick deployment**: No training time needed
5. **Privacy concerns**: Keep data separate from model
6. **Multiple sources**: Different databases for different topics

Example: Customer support bot for a software product - documentation changes with each release, and you need to cite specific help articles.

---

**Q3: When would you choose fine-tuning over RAG?**

**A:** Choose fine-tuning when:

1. **Consistent output format**: Always JSON, specific schema
2. **Brand voice**: Particular tone and style
3. **Domain language**: Medical, legal, technical jargon
4. **Implicit patterns**: Reasoning style that's hard to prompt
5. **Low latency critical**: Can't afford retrieval time
6. **Offline deployment**: No database connection available

Example: A legal document drafter that must always use proper legal terminology and formatting conventions.

---

**Q4: Can you combine RAG and fine-tuning? Why would you?**

**A:** Yes! Hybrid approaches are powerful:

**How it works**:
1. Fine-tune model for desired behavior/style
2. Use RAG to provide knowledge at query time
3. Fine-tuned model generates using retrieved context

**Why combine**:
- Get consistent style (fine-tuning) + fresh knowledge (RAG)
- Better grounding - fine-tuned model knows how to use context
- Handle both behavior and knowledge requirements

**Example**: Enterprise chatbot that needs brand voice (fine-tuned) but also accurate product information (RAG from documentation).

---

### 🟡 MEDIUM Level

**Q5: How do you decide on the data requirements for each approach?**

**A:** Data requirements differ significantly:

**RAG**:
- Documents in their natural form
- Minimal preprocessing
- Can use existing documentation
- No labeling required
- Scale: Can handle millions of documents

**Fine-tuning**:
- Curated input-output pairs
- Often needs manual labeling
- Quality > quantity
- Typically 100-10,000 examples
- Must represent desired behavior

**Data preparation effort**:
| Approach | Effort | Type |
|----------|--------|------|
| RAG | Low | Document ingestion |
| Fine-tuning | High | Curated examples |
| Hybrid | Medium-High | Both types |

---

**Q6: How do you handle knowledge updates in each approach?**

**A:** Update strategies differ:

**RAG Updates**:
```
1. Add/update documents in database
2. Re-embed changed documents
3. Update vector index
4. Immediately available
Time: Minutes to hours
```

**Fine-tuning Updates**:
```
1. Collect new training examples
2. Run training job
3. Evaluate new model
4. Deploy new model version
Time: Hours to days
```

**Hybrid strategy for frequent updates**:
- Keep stable knowledge in fine-tuned model
- Use RAG for frequently changing information
- Retrain periodically (monthly/quarterly) for accumulated changes

---

**Q7: Compare the latency characteristics of RAG vs fine-tuning.**

**A:** Latency breakdown:

**RAG Pipeline**:
```
Query embedding:     50-100ms
Vector search:       20-50ms
Reranking:          100-200ms (optional)
LLM generation:      500-2000ms
Context tokens:      +20-50% generation time
─────────────────────────────
Total:              700-2400ms
```

**Fine-tuned Model**:
```
LLM generation:      500-2000ms
(no retrieval overhead)
(potentially shorter prompts)
─────────────────────────────
Total:              500-2000ms
```

**Latency optimization options**:
- RAG: Cache embeddings, pre-compute common queries
- Fine-tuning: Quantization, distillation, smaller models
- Both: Streaming responses, async processing

---

**Q8: How do hallucination risks compare between approaches?**

**A:** Hallucination analysis:

**RAG**:
- ✅ Grounded in retrieved documents
- ✅ Can verify against sources
- ⚠️ May hallucinate if retrieval fails
- ⚠️ Can misinterpret context
- Mitigation: Citation requirements, faithfulness checks

**Fine-tuning**:
- ❌ May confidently state trained patterns
- ❌ Hard to verify source
- ❌ Can interpolate incorrectly
- ⚠️ May not know its limitations
- Mitigation: Uncertainty calibration, validation sets

**Hybrid advantage**: Fine-tuned model can learn to use context properly, while RAG provides verifiable sources. Best hallucination resistance.

---

### 🔴 HARD Level

**Q9: Design a system that dynamically chooses between RAG and fine-tuning responses.**

**A:** Adaptive system architecture:

```mermaid
flowchart TB
    Q[Query] --> QC[Query Classifier]
    
    QC --> |Knowledge lookup| RAG[RAG Path]
    QC --> |Behavioral/Format| FT[Fine-tuned Path]
    QC --> |Uncertain| Both[Both Paths]
    
    RAG --> RR[RAG Response]
    FT --> FR[FT Response]
    Both --> RR & FR
    
    RR --> Eval{Evaluate}
    FR --> Eval
    
    Eval --> |RAG better| RR2[Use RAG]
    Eval --> |FT better| FR2[Use FT]
    Eval --> |Merge| M[Merge Responses]
    
    RR2 & FR2 & M --> Final[Final Response]
```

**Query classification signals**:
- Contains question words → likely RAG
- Asks for specific format → likely fine-tuned
- References documents → RAG
- Style/tone requirements → fine-tuned

**Runtime selection**:
```python
def adaptive_query(query: str) -> str:
    # Classify query
    query_type = classifier.classify(query)
    
    if query_type == "knowledge":
        return rag_system.query(query)
    elif query_type == "behavioral":
        return finetuned_model.query(query)
    else:
        # Run both, evaluate, select
        rag_response = rag_system.query(query)
        ft_response = finetuned_model.query(query)
        
        # Evaluate which is better
        scores = evaluator.compare(query, rag_response, ft_response)
        return rag_response if scores["rag"] > scores["ft"] else ft_response
```

---

**Q10: How would you migrate from a fine-tuning-only system to a hybrid RAG+fine-tuning system?**

**A:** Migration strategy:

```
┌─────────────────────────────────────────────────────────────┐
│              Migration Plan: FT → Hybrid                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PHASE 1: PREPARATION (2-4 weeks)                           │
│  ├── Audit current fine-tuned model capabilities            │
│  ├── Identify knowledge that should be externalized         │
│  ├── Collect and structure documents for RAG                │
│  └── Build evaluation dataset                                │
│                                                              │
│  PHASE 2: RAG INFRASTRUCTURE (2-3 weeks)                    │
│  ├── Deploy vector database                                 │
│  ├── Set up embedding pipeline                              │
│  ├── Index documents                                         │
│  └── Build retrieval service                                 │
│                                                              │
│  PHASE 3: INTEGRATION (2-3 weeks)                           │
│  ├── Modify prompts to accept RAG context                   │
│  ├── Fine-tune model to use context properly                │
│  ├── Build prompt templates with context injection          │
│  └── Implement fallback logic                                │
│                                                              │
│  PHASE 4: SHADOW MODE (2 weeks)                             │
│  ├── Run both systems in parallel                           │
│  ├── Compare outputs on eval set                            │
│  ├── Log discrepancies for analysis                         │
│  └── Tune retrieval parameters                              │
│                                                              │
│  PHASE 5: GRADUAL ROLLOUT                                   │
│  ├── 10% traffic → hybrid system                            │
│  ├── Monitor quality metrics                                │
│  ├── 50% traffic if metrics hold                            │
│  └── 100% traffic, deprecate old system                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key considerations**:
- Don't lose capabilities during migration
- Maintain behavioral consistency
- Update fine-tuning to handle context well
- Set up proper A/B testing framework

---

**Q11: Design a cost optimization strategy for a hybrid RAG + fine-tuning system.**

**A:** Cost optimization architecture:

```mermaid
flowchart TB
    Q[Query] --> Cache{In Cache?}
    Cache -->|Hit| CR[Cached Response]
    Cache -->|Miss| Router
    
    Router{Query Router} --> |Simple| Small[Small FT Model]
    Router --> |Knowledge| RAG[RAG + Medium LLM]
    Router --> |Complex| Large[Large FT Model]
    
    Small --> Cost1["$0.001/query"]
    RAG --> Cost2["$0.01/query"]
    Large --> Cost3["$0.05/query"]
    
    Cost1 & Cost2 & Cost3 --> Response
    Response --> CacheStore[Store in Cache]
```

**Optimization strategies**:

1. **Query routing by complexity**:
   - Simple queries → smallest model
   - Knowledge queries → RAG
   - Complex reasoning → larger model

2. **Caching layers**:
   - Exact query cache
   - Semantic similarity cache
   - Embedding cache

3. **RAG optimizations**:
   - Batch embedding queries
   - Limit retrieved chunks
   - Compress context before prompt

4. **Fine-tuning optimizations**:
   - Distill large model to smaller
   - Quantize for inference
   - Use LoRA adapters (cheaper to train)

5. **Hybrid cost model**:
```python
cost_per_query = (
    embedding_cost +  # ~$0.0001
    vector_search_cost +  # ~$0.0001
    context_tokens * input_price +  # Variable
    output_tokens * output_price  # Variable
)
```

---

### 🏗️ ARCHITECT Level

**Q12: Design a hybrid system for a large enterprise with multiple business units, each with different knowledge bases and behavioral requirements.**

**A:** Enterprise hybrid architecture:

```
┌─────────────────────────────────────────────────────────────┐
│            Enterprise Hybrid RAG + FT Platform               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SHARED INFRASTRUCTURE LAYER                                │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  [API Gateway] → [Auth] → [Rate Limit] → [Routing]   │ │
│  └───────────────────────────────────────────────────────┘ │
│                           │                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │               Shared Services                          │ │
│  │  [Embedding Service] [Base LLM Pool] [Observability] │ │
│  └───────────────────────────────────────────────────────┘ │
│                           │                                  │
│  BUSINESS UNIT ISOLATION LAYER                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │   BU: Sales │ │ BU: Support │ │ BU: Legal   │          │
│  ├─────────────┤ ├─────────────┤ ├─────────────┤          │
│  │ RAG Index:  │ │ RAG Index:  │ │ RAG Index:  │          │
│  │ - CRM docs  │ │ - KB articles│ │ - Contracts │          │
│  │ - Proposals │ │ - Tickets   │ │ - Policies  │          │
│  ├─────────────┤ ├─────────────┤ ├─────────────┤          │
│  │ FT Adapter: │ │ FT Adapter: │ │ FT Adapter: │          │
│  │ - Sales tone│ │ - Support   │ │ - Legal     │          │
│  │ - Persuasive│ │ - Empathetic│ │ - Formal    │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
│                                                              │
│  CROSS-FUNCTIONAL LAYER                                     │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  [Shared Knowledge Graph] [Company Policies RAG]      │ │
│  │  [Brand Guidelines FT] [Compliance Guardrails]        │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                              │
│  GOVERNANCE LAYER                                           │
│  ├── Access control per BU                                 │
│  ├── Audit logging                                         │
│  ├── Model versioning                                      │
│  ├── Cost allocation                                       │
│  └── Quality monitoring                                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key design decisions**:
1. **Shared base, specialized adapters**: LoRA adapters per BU on shared base model
2. **Isolated RAG indices**: Each BU owns their knowledge
3. **Cross-BU knowledge**: Shared policies and guidelines
4. **Governance**: Centralized control, distributed ownership

---

**Q13: How would you evaluate whether to invest in fine-tuning vs expanding RAG for a specific improvement goal?**

**A:** Investment decision framework:

```
┌─────────────────────────────────────────────────────────────┐
│           Improvement Investment Decision                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  STEP 1: DEFINE THE GAP                                     │
│  ├── What specific capability is missing?                  │
│  ├── Is it knowledge or behavior?                          │
│  └── Quantify current vs target performance                │
│                                                              │
│  STEP 2: ESTIMATE RAG IMPROVEMENT                           │
│  ├── Would better retrieval help?                          │
│  │   - Try: better chunking, reranker, more docs          │
│  │   - Cost: Engineering time, infra costs                 │
│  │   - Timeline: 1-2 weeks                                 │
│  └── Test with prototype                                   │
│                                                              │
│  STEP 3: ESTIMATE FINE-TUNING IMPROVEMENT                   │
│  ├── Would example-based learning help?                    │
│  │   - Data collection effort                              │
│  │   - Training compute costs                              │
│  │   - Timeline: 2-4 weeks                                 │
│  └── Test with small experiment                            │
│                                                              │
│  STEP 4: COMPARE ROI                                        │
│  │                                                          │
│  │  RAG Investment:                                        │
│  │  ├── Cost: $X (infra + engineering)                    │
│  │  ├── Expected improvement: Y%                          │
│  │  ├── Time to value: 1-2 weeks                          │
│  │  └── Maintenance: Ongoing index updates                │
│  │                                                          │
│  │  Fine-tuning Investment:                                │
│  │  ├── Cost: $X (data + training + hosting)              │
│  │  ├── Expected improvement: Y%                          │
│  │  ├── Time to value: 3-4 weeks                          │
│  │  └── Maintenance: Periodic retraining                  │
│  │                                                          │
│  STEP 5: DECISION MATRIX                                    │
│                                                              │
│  | Factor          | RAG | FT | Weight |                   │
│  |-----------------|-----|-----|--------|                   │
│  | Expected gain   | ?   | ?   | 0.3    |                   │
│  | Time to value   | ?   | ?   | 0.2    |                   │
│  | Cost (1yr)      | ?   | ?   | 0.2    |                   │
│  | Maintenance     | ?   | ?   | 0.15   |                   │
│  | Risk            | ?   | ?   | 0.15   |                   │
│  |-----------------|-----|-----|--------|                   │
│  | WEIGHTED SCORE  | ?   | ?   |        |                   │
│                                                              │
│  STEP 6: EXPERIMENT BEFORE COMMITTING                       │
│  ├── Run small-scale test of winning approach              │
│  ├── Validate expected improvement                         │
│  └── Then invest in full implementation                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Rules of thumb**:
- If gap is "doesn't know X" → Start with RAG
- If gap is "doesn't do X well" → Consider fine-tuning
- If both → Test RAG first (faster), add fine-tuning if needed
- Always prototype before full investment
