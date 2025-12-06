# 01. Tokenization Fundamentals

## 🧠 Core Intuition

**What is tokenization?**
Tokenization is the process of breaking text into smaller units (tokens) that an LLM can understand. Think of it like breaking a sentence into "words" - but smarter, handling subwords, special characters, and multiple languages efficiently.

**Why does it matter?**
- LLMs don't see text - they see numbers (token IDs)
- Token count affects cost, latency, and context limits
- Tokenization quality impacts model performance
- Understanding tokens helps debug weird model behaviors

---

## 📊 Tokenization Pipeline

```mermaid
flowchart LR
    subgraph Input
        A[Raw Text] --> B[Normalization]
    end
    
    subgraph Tokenization
        B --> C[Pre-tokenization]
        C --> D[Subword Algorithm]
        D --> E[Token IDs]
    end
    
    subgraph Output
        E --> F[Embedding Lookup]
        F --> G[Model Input]
    end
    
    style A fill:#e1f5fe
    style G fill:#c8e6c9
```

---

## 🔤 Major Tokenization Algorithms

### Algorithm Comparison

```mermaid
graph TB
    subgraph BPE["BPE (Byte Pair Encoding)"]
        BPE1[Start with characters]
        BPE2[Merge frequent pairs]
        BPE3[Build vocabulary]
        BPE1 --> BPE2 --> BPE3
    end
    
    subgraph WP["WordPiece"]
        WP1[Start with characters]
        WP2[Maximize likelihood]
        WP3[Add ## prefix for subwords]
        WP1 --> WP2 --> WP3
    end
    
    subgraph SP["SentencePiece"]
        SP1[Treat text as raw bytes]
        SP2[Language agnostic]
        SP3[Includes whitespace]
        SP1 --> SP2 --> SP3
    end
    
    subgraph UP["Unigram"]
        UP1[Start with large vocab]
        UP2[Remove by loss impact]
        UP3[Probabilistic selection]
        UP1 --> UP2 --> UP3
    end
```

### Quick Reference Table

| Algorithm | Used By | Key Feature | Vocab Size |
|-----------|---------|-------------|------------|
| **BPE** | GPT-2/3/4, Claude | Frequency-based merging | 50K-100K |
| **WordPiece** | BERT, DistilBERT | Likelihood maximization | 30K |
| **SentencePiece** | T5, LLaMA | Language-agnostic | 32K-256K |
| **Unigram** | XLNet, ALBERT | Probabilistic | 32K |
| **Tiktoken** | OpenAI GPT-4 | Optimized BPE | 100K+ |

---

## 🔍 BPE Deep Dive

### How BPE Works

```mermaid
sequenceDiagram
    participant T as Text
    participant V as Vocabulary
    participant M as Merge Rules
    
    Note over T: "lowest" → ['l','o','w','e','s','t']
    
    T->>V: Initialize with characters
    V->>M: Find most frequent pair ('e','s')
    M->>V: Add 'es' to vocabulary
    V->>M: Find next pair ('es','t')
    M->>V: Add 'est' to vocabulary
    V->>M: Find next pair ('l','o')
    M->>V: Add 'lo' to vocabulary
    
    Note over T: "lowest" → ['lo','w','est']
```

### BPE Example Step-by-Step

```
Initial: "low lower lowest"

Step 1: Character split
['l','o','w',' ','l','o','w','e','r',' ','l','o','w','e','s','t']

Step 2: Count pairs
('l','o'): 3, ('o','w'): 3, ('w','e'): 2, ('e','r'): 1, ('e','s'): 1

Step 3: Merge most frequent ('l','o') → 'lo'
['lo','w',' ','lo','w','e','r',' ','lo','w','e','s','t']

Step 4: Count again, merge ('lo','w') → 'low'
['low',' ','low','e','r',' ','low','e','s','t']

Final vocabulary includes: 'low', 'er', 'est', etc.
```

---

## 📈 Token Economics

### Cost Implications

```mermaid
graph LR
    subgraph Costs
        A[Input Tokens] -->|$0.01/1K| B[API Cost]
        C[Output Tokens] -->|$0.03/1K| B
    end
    
    subgraph Optimization
        D[Prompt Compression] --> E[Fewer Tokens]
        F[Response Limits] --> E
        E --> G[Lower Cost]
    end
    
    B --> H{Total Bill}
    G --> H
```

### Token Count Variations

| Text | GPT-4 Tokens | Claude Tokens | LLaMA Tokens |
|------|-------------|---------------|--------------|
| "Hello world" | 2 | 2 | 2 |
| "Tokenization" | 3 | 2-3 | 3-4 |
| "日本語" (Japanese) | 3-5 | 2-4 | 3-6 |
| Code snippet (100 chars) | ~25-40 | ~25-35 | ~30-45 |

---

## ⚠️ Common Tokenization Issues

### Problem Patterns

```mermaid
graph TB
    subgraph Issues
        I1[Whitespace Sensitivity]
        I2[Number Handling]
        I3[Special Characters]
        I4[Multilingual Text]
        I5[Code Tokenization]
    end
    
    subgraph Examples
        E1["'hello' vs ' hello'<br/>Different tokens!"]
        E2["'1000' might be<br/>['1','000'] or ['1000']"]
        E3["Emojis often<br/>multiple tokens"]
        E4["CJK characters<br/>token-expensive"]
        E5["Variable names<br/>often split"]
    end
    
    I1 --> E1
    I2 --> E2
    I3 --> E3
    I4 --> E4
    I5 --> E5
```

---

## 💻 Practical Code Examples

### Counting Tokens (Python)

```python
import tiktoken

# For GPT-4
enc = tiktoken.encoding_for_model("gpt-4")
text = "Hello, how are you?"
tokens = enc.encode(text)
print(f"Token count: {len(tokens)}")  # Output: 6
print(f"Tokens: {tokens}")  # Output: [9906, 11, 1268, 527, 499, 30]

# Decode back
decoded = enc.decode(tokens)
print(f"Decoded: {decoded}")  # Output: "Hello, how are you?"

# See individual tokens
for token in tokens:
    print(f"{token} -> '{enc.decode([token])}'")
```

### Token-Aware Chunking

```python
def chunk_by_tokens(text: str, max_tokens: int = 1000, overlap: int = 100):
    """Split text into chunks respecting token limits."""
    enc = tiktoken.encoding_for_model("gpt-4")
    tokens = enc.encode(text)
    
    chunks = []
    start = 0
    
    while start < len(tokens):
        end = start + max_tokens
        chunk_tokens = tokens[start:end]
        chunk_text = enc.decode(chunk_tokens)
        chunks.append(chunk_text)
        start = end - overlap  # Overlap for context continuity
    
    return chunks
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: What is tokenization and why is it necessary for LLMs?**

**A:** Tokenization converts raw text into numerical tokens that neural networks can process. LLMs can't directly understand text - they work with numerical representations. Tokenization creates a mapping between text segments and integers, enabling the model to process language mathematically. It's the essential bridge between human-readable text and machine-processable numbers.

---

**Q2: What's the difference between word-level and subword tokenization?**

**A:** Word-level tokenization splits text by spaces/punctuation, creating one token per word. Problems: huge vocabulary, can't handle unknown words, poor for morphologically rich languages.

Subword tokenization breaks words into smaller meaningful pieces. "unhappiness" might become ["un", "happi", "ness"]. Benefits: smaller vocabulary, handles unknown words by decomposition, works across languages. This is why modern LLMs use subword methods like BPE.

---

**Q3: What is BPE and how does it work?**

**A:** Byte Pair Encoding (BPE) is a subword tokenization algorithm:
1. Start with individual characters as initial vocabulary
2. Count all adjacent character pairs in the training corpus
3. Merge the most frequent pair into a new token
4. Repeat until vocabulary reaches desired size

Example: If "th" appears most frequently, merge into single token. Then "the" might become the next merge. This builds up common subwords automatically from data.

---

**Q4: Why do different models have different token counts for the same text?**

**A:** Different models use:
- Different tokenization algorithms (BPE vs WordPiece vs SentencePiece)
- Different training data (affecting which merges were learned)
- Different vocabulary sizes (50K vs 100K tokens)
- Different handling of whitespace and special characters

A word like "tokenization" might be 1 token in one model but 3 tokens in another based on whether it appeared frequently in training data.

---

### 🟡 MEDIUM Level

**Q5: How does tokenization affect model costs and context windows?**

**A:** Direct impacts:
- **Cost**: API pricing is per-token (input + output). Inefficient tokenization = higher bills. A verbose prompt might cost 2-3x more than an optimized one.
- **Context window**: Models have token limits (4K, 8K, 128K). Longer documents need more efficient tokenization or chunking strategies.
- **Latency**: More tokens = more computation = slower responses.

Optimization strategies:
- Compress prompts by removing redundancy
- Use abbreviations the model understands
- Choose models with tokenizers efficient for your language/domain

---

**Q6: Explain the tokenization challenges with non-English languages.**

**A:** Non-English challenges:

1. **Token efficiency**: CJK characters often require 2-4x more tokens than equivalent English. "Hello" (1-2 tokens) vs "你好" (2-4 tokens for same meaning).

2. **Vocabulary coverage**: Tokenizers trained primarily on English have poor coverage of other scripts, leading to more character-level fallback.

3. **Semantic boundaries**: Word boundaries in languages like Chinese/Japanese aren't marked by spaces, complicating tokenization.

4. **Script mixing**: Documents mixing scripts (English + Arabic) may have inconsistent tokenization at boundaries.

Mitigation: Use models with multilingual tokenizers (mT5, XLM-R) or language-specific models for non-English tasks.

---

**Q7: How would you debug a case where the model gives inconsistent outputs for semantically similar inputs?**

**A:** Tokenization debugging approach:

1. **Tokenize both inputs**: Compare token sequences
```python
tokens_a = tokenizer.encode("What's the weather?")
tokens_b = tokenizer.encode("What is the weather?")
# Different contractions = different tokens
```

2. **Check for hidden characters**: Whitespace, zero-width characters, different quote types
3. **Examine token boundaries**: Same word might split differently based on context
4. **Test with explicit tokenization**: Force consistent tokenization through normalization

Often, "semantically similar" inputs have very different token representations, leading to different model behavior.

---

**Q8: What is SentencePiece and when would you use it over BPE?**

**A:** SentencePiece is a language-agnostic tokenizer that:
- Treats input as raw byte stream (no pre-tokenization needed)
- Includes whitespace in tokens (preserves exact text reconstruction)
- Works identically across all languages
- Supports both BPE and Unigram algorithms

Use SentencePiece when:
- Building multilingual models
- Need exact text reconstruction (whitespace matters)
- Working with languages without clear word boundaries
- Want consistent behavior across scripts

Use standard BPE when:
- English-focused applications
- Integration with existing GPT-family workflows
- Using OpenAI/Anthropic APIs (they use their own tokenizers)

---

### 🔴 HARD Level

**Q9: Design a token-efficient prompt compression system.**

**A:** Architecture for prompt compression:

```
┌─────────────────────────────────────────────────────────┐
│                  Prompt Compression Pipeline             │
├─────────────────────────────────────────────────────────┤
│  1. Semantic Analysis                                    │
│     - Identify core intent and required context          │
│     - Extract key entities and relationships             │
│                                                          │
│  2. Redundancy Removal                                   │
│     - Remove filler words ("please", "could you")        │
│     - Deduplicate repeated information                   │
│     - Compress examples to minimal representations       │
│                                                          │
│  3. Token-Aware Rewriting                               │
│     - Replace multi-token phrases with single tokens     │
│     - Use model-known abbreviations                      │
│     - Restructure for tokenizer efficiency               │
│                                                          │
│  4. Validation                                           │
│     - Ensure semantic equivalence                        │
│     - Verify token reduction achieved                    │
│     - Test output quality maintained                     │
└─────────────────────────────────────────────────────────┘
```

Implementation considerations:
- Cache compressed versions of common prompt templates
- Use smaller model to pre-compress for larger model calls
- A/B test compression levels vs output quality
- Set minimum quality thresholds

---

**Q10: How would you handle tokenization for a code-generation model supporting 50+ programming languages?**

**A:** Multi-language code tokenization strategy:

1. **Hybrid vocabulary approach**:
   - Base subword vocabulary for natural language
   - Special tokens for common code patterns (`def`, `function`, `class`)
   - Language-specific tokens for frequent constructs

2. **Structural tokenization**:
   - Preserve meaningful code boundaries (not mid-identifier)
   - Handle indentation consistently (important for Python)
   - Special tokens for brackets, operators

3. **Training data balance**:
   - Ensure vocabulary learned from balanced language distribution
   - Prevent English-code bias from dominating

4. **Special handling**:
   - Preserve string literals atomically when possible
   - Handle comments in natural language vs code differently
   - Manage escape sequences and special characters

5. **Evaluation metrics**:
   - Token efficiency per language
   - Reconstruction accuracy
   - Impact on downstream code completion quality

---

**Q11: Explain the trade-offs between vocabulary size in tokenization.**

**A:** Vocabulary size trade-offs:

**Larger Vocabulary (100K+)**:
✅ More words as single tokens → efficient for common text
✅ Better handling of domain-specific terms
✅ Fewer tokens needed for typical inputs
❌ Larger embedding matrix → more memory
❌ Rare tokens poorly trained → embedding quality issues
❌ Slower lookup in some implementations

**Smaller Vocabulary (30K-)**:
✅ All tokens well-trained with many examples
✅ Smaller model footprint
✅ Better generalization to OOV words via subwords
❌ More tokens per input → higher costs, latency
❌ Longer sequences for same text
❌ Context window fills faster

**Optimal choice depends on**:
- Deployment constraints (memory, latency requirements)
- Domain (specialized terminology vs general text)
- Languages supported (more languages → need larger vocab)
- Cost sensitivity (token-based pricing)

---

### 🏗️ ARCHITECT Level

**Q12: Design a tokenization strategy for a multi-modal foundation model handling text, code, and structured data (JSON, SQL).**

**A:** Multi-modal tokenization architecture:

```
┌────────────────────────────────────────────────────────────────┐
│              Multi-Modal Tokenization Framework                 │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ Text Input  │  │ Code Input  │  │Struct Input │            │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │
│         │                │                │                    │
│         ▼                ▼                ▼                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  Detector   │  │  Detector   │  │  Detector   │            │
│  │(NL vs mixed)│  │(Lang ID)    │  │(JSON/SQL/.) │            │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │
│         │                │                │                    │
│         ▼                ▼                ▼                    │
│  ┌─────────────────────────────────────────────────┐          │
│  │           Unified Vocabulary (150K tokens)       │          │
│  │  ┌─────────┬─────────┬─────────┬─────────┐     │          │
│  │  │ Text    │ Code    │ Struct  │ Special │     │          │
│  │  │ 50K     │ 40K     │ 20K     │ 40K     │     │          │
│  │  └─────────┴─────────┴─────────┴─────────┘     │          │
│  └──────────────────────┬──────────────────────────┘          │
│                         │                                      │
│                         ▼                                      │
│  ┌─────────────────────────────────────────────────┐          │
│  │            Special Token Management              │          │
│  │  <|text|> <|code:python|> <|json|> <|sql|>     │          │
│  │  Modality markers for context switching          │          │
│  └─────────────────────────────────────────────────┘          │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

Key design decisions:
1. **Modality detection layer** - Route inputs to appropriate sub-tokenizers
2. **Shared embedding space** - Enable cross-modal understanding
3. **Special tokens** - Clear modality boundaries for model attention
4. **Balanced training** - Ensure all modalities well-represented

---

**Q13: How would you migrate a production system from one tokenizer to another without service disruption?**

**A:** Tokenizer migration strategy:

```
Phase 1: Preparation (2-4 weeks)
├── Audit all tokenizer usage points
├── Create compatibility layer supporting both tokenizers
├── Build comprehensive test suite
└── Establish rollback procedures

Phase 2: Shadow Mode (2 weeks)
├── Run new tokenizer in parallel
├── Log discrepancies between old and new
├── Measure latency and cost differences
└── Identify edge cases

Phase 3: Gradual Rollout
├── 1% traffic → monitor metrics
├── 10% traffic → validate at scale
├── 50% traffic → stress test
└── 100% traffic → full migration

Phase 4: Cleanup
├── Remove old tokenizer code paths
├── Update documentation
├── Archive old token mappings
└── Update monitoring dashboards
```

Critical considerations:
- **Cached data**: Re-tokenize or dual-encode cached prompts
- **Fine-tuned models**: May need retraining with new tokenizer
- **Token limits