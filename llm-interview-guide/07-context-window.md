# 07. Context Window Management

## 🧠 Core Intuition

**What is a context window?**
The context window is the maximum amount of text (measured in tokens) that an LLM can process in a single request. It includes both the input (prompt + context) and the output (response).

**Why does it matter?**
- Limits how much information you can provide
- Affects cost (more tokens = higher cost)
- Impacts latency (longer context = slower)
- Determines RAG and conversation design

---

## 📊 Context Window Sizes

```mermaid
graph LR
    subgraph "Model Context Windows (2024)"
        G1["GPT-4o<br/>128K tokens"]
        G2["GPT-4 Turbo<br/>128K tokens"]
        C1["Claude 3.5<br/>200K tokens"]
        C2["Claude 3 Opus<br/>200K tokens"]
        G3["Gemini 1.5 Pro<br/>1M tokens"]
        L1["Llama 3.1<br/>128K tokens"]
    end
    
    style G3 fill:#c8e6c9
```

### Token Estimation Reference

| Content Type | ~Tokens per Unit |
|--------------|------------------|
| English word | 1.3 tokens |
| Code line | 5-10 tokens |
| Page of text | 400-500 tokens |
| Average email | 200-300 tokens |
| 1 MB of text | ~250K tokens |

---

## 🏗️ Context Window Architecture

```mermaid
flowchart TB
    subgraph "Context Window Allocation"
        direction TB
        
        SW[System Prompt<br/>500-2000 tokens]
        CTX[Retrieved Context<br/>Variable]
        HIST[Conversation History<br/>Variable]
        USR[User Message<br/>Variable]
        RES[Reserved for Response<br/>1000-4000 tokens]
        
        SW --> CTX --> HIST --> USR --> RES
    end
    
    subgraph "Budget Management"
        TOT["Total Budget: 128K"]
        USED["Used: System + Context + History + User"]
        AVAIL["Available for Response"]
    end
    
    style RES fill:#fff9c4
```

---

## 📐 Context Budget Planning

```mermaid
flowchart LR
    subgraph "Budget Allocation Strategy"
        T[Total Context] --> S[System: 5-10%]
        T --> R[RAG Context: 30-50%]
        T --> H[History: 20-30%]
        T --> U[User Input: 5-10%]
        T --> O[Output Reserve: 10-20%]
    end
```

### Example Budget for 32K Context

| Component | Tokens | Percentage |
|-----------|--------|------------|
| System Prompt | 1,500 | 5% |
| RAG Context | 12,000 | 37% |
| Conversation History | 8,000 | 25% |
| User Message | 2,500 | 8% |
| **Output Reserve** | **8,000** | **25%** |

---

## 🔄 Context Management Strategies

```mermaid
flowchart TB
    subgraph "Strategies"
        subgraph Truncation["Truncation"]
            T1[Keep recent messages]
            T2[Drop oldest first]
            T3[Simple but lossy]
        end
        
        subgraph Summarization["Summarization"]
            S1[Compress old messages]
            S2[Maintain key info]
            S3[LLM-based summary]
        end
        
        subgraph Sliding["Sliding Window"]
            SL1[Fixed recent window]
            SL2[+ Key message pinning]
            SL3[Hybrid approach]
        end
        
        subgraph Hierarchical["Hierarchical"]
            H1[Recent: full detail]
            H2[Medium: summarized]
            H3[Old: key facts only]
        end
    end
```

---

## 📊 Lost-in-the-Middle Problem

```mermaid
graph TB
    subgraph "Attention Distribution"
        direction LR
        B["Beginning<br/>High Attention ✓"]
        M["Middle<br/>Low Attention ✗"]
        E["End<br/>High Attention ✓"]
    end
    
    subgraph "Impact"
        I1["Information in middle<br/>may be missed"]
        I2["Critical info should be<br/>at start or end"]
    end
    
    B --> I2
    E --> I2
    M --> I1
    
    style M fill:#ffcdd2
    style B fill:#c8e6c9
    style E fill:#c8e6c9
```

### Mitigation Strategies

```mermaid
flowchart TB
    subgraph "Solutions"
        S1["Place key info at start/end"]
        S2["Repeat important context"]
        S3["Use explicit references"]
        S4["Chunk and reorder"]
        S5["Multi-pass processing"]
    end
```

---

## 💻 Code Examples

### Context Budget Manager

```python
from dataclasses import dataclass
from typing import List, Optional
import tiktoken

@dataclass
class ContextBudget:
    total_tokens: int
    system_tokens: int
    rag_tokens: int
    history_tokens: int
    user_tokens: int
    response_reserve: int
    
    @property
    def available_for_content(self) -> int:
        return self.total_tokens - self.system_tokens - self.response_reserve


class ContextManager:
    def __init__(
        self,
        model: str = "gpt-4",
        max_tokens: int = 128000,
        response_reserve: int = 4000
    ):
        self.model = model
        self.max_tokens = max_tokens
        self.response_reserve = response_reserve
        self.encoder = tiktoken.encoding_for_model(model)
    
    def count_tokens(self, text: str) -> int:
        """Count tokens in text."""
        return len(self.encoder.encode(text))
    
    def allocate_budget(
        self,
        system_prompt: str,
        user_message: str,
        rag_ratio: float = 0.4,
        history_ratio: float = 0.3
    ) -> ContextBudget:
        """Calculate token budget allocation."""
        system_tokens = self.count_tokens(system_prompt)
        user_tokens = self.count_tokens(user_message)
        
        available = self.max_tokens - system_tokens - user_tokens - self.response_reserve
        
        rag_tokens = int(available * rag_ratio)
        history_tokens = int(available * history_ratio)
        
        return ContextBudget(
            total_tokens=self.max_tokens,
            system_tokens=system_tokens,
            rag_tokens=rag_tokens,
            history_tokens=history_tokens,
            user_tokens=user_tokens,
            response_reserve=self.response_reserve
        )
    
    def truncate_to_budget(
        self,
        items: List[str],
        budget: int,
        keep_last: bool = True
    ) -> List[str]:
        """Truncate list of items to fit within token budget."""
        if keep_last:
            items = list(reversed(items))
        
        result = []
        used = 0
        
        for item in items:
            item_tokens = self.count_tokens(item)
            if used + item_tokens <= budget:
                result.append(item)
                used += item_tokens
            else:
                break
        
        if keep_last:
            result = list(reversed(result))
        
        return result
    
    def build_context(
        self,
        system_prompt: str,
        user_message: str,
        rag_chunks: List[str],
        history: List[dict],
        rag_ratio: float = 0.4,
        history_ratio: float = 0.3
    ) -> dict:
        """Build context within budget."""
        budget = self.allocate_budget(
            system_prompt, user_message, rag_ratio, history_ratio
        )
        
        # Truncate RAG chunks
        truncated_rag = self.truncate_to_budget(
            rag_chunks, budget.rag_tokens, keep_last=False
        )
        
        # Truncate history (keep recent)
        history_texts = [
            f"{msg['role']}: {msg['content']}" 
            for msg in history
        ]
        truncated_history = self.truncate_to_budget(
            history_texts, budget.history_tokens, keep_last=True
        )
        
        # Build final context
        rag_context = "\n\n".join(truncated_rag) if truncated_rag else ""
        history_context = "\n".join(truncated_history) if truncated_history else ""
        
        return {
            "system": system_prompt,
            "context": rag_context,
            "history": history_context,
            "user": user_message,
            "budget": budget
        }


# Usage
manager = ContextManager(model="gpt-4", max_tokens=128000)

context = manager.build_context(
    system_prompt="You are a helpful assistant...",
    user_message="What is the return policy?",
    rag_chunks=["Policy doc 1...", "Policy doc 2...", "Policy doc 3..."],
    history=[
        {"role": "user", "content": "Hi"},
        {"role": "assistant", "content": "Hello! How can I help?"},
    ]
)

print(f"RAG tokens used: {manager.count_tokens(context['context'])}")
print(f"History tokens used: {manager.count_tokens(context['history'])}")
```

### Conversation Summarization

```python
class ConversationSummarizer:
    def __init__(self, llm_client, target_tokens: int = 500):
        self.llm = llm_client
        self.target_tokens = target_tokens
    
    def summarize_conversation(self, messages: List[dict]) -> str:
        """Summarize conversation history to fit budget."""
        conversation = "\n".join([
            f"{msg['role']}: {msg['content']}" 
            for msg in messages
        ])
        
        prompt = f"""Summarize this conversation concisely, preserving:
1. Key topics discussed
2. Important decisions or conclusions
3. User preferences mentioned
4. Unresolved questions

Keep summary under {self.target_tokens} tokens.

Conversation:
{conversation}

Summary:"""
        
        return self.llm.complete(prompt, max_tokens=self.target_tokens)
    
    def hierarchical_compress(
        self,
        messages: List[dict],
        recent_full: int = 5,
        summary_budget: int = 500
    ) -> dict:
        """Keep recent messages full, summarize older ones."""
        if len(messages) <= recent_full:
            return {
                "summary": None,
                "recent": messages
            }
        
        old_messages = messages[:-recent_full]
        recent_messages = messages[-recent_full:]
        
        summary = self.summarize_conversation(old_messages)
        
        return {
            "summary": summary,
            "recent": recent_messages
        }


# Usage
summarizer = ConversationSummarizer(llm_client)

compressed = summarizer.hierarchical_compress(
    messages=long_conversation,
    recent_full=5,
    summary_budget=500
)

# Use in prompt
prompt = f"""Previous conversation summary:
{compressed['summary']}

Recent messages:
{format_messages(compressed['recent'])}

User: {new_message}
"""
```

### Sliding Window with Pinned Messages

```python
class SlidingWindowManager:
    def __init__(self, window_size: int = 10):
        self.window_size = window_size
        self.pinned_messages = []
        self.messages = []
    
    def add_message(self, role: str, content: str, pin: bool = False):
        """Add message to history."""
        message = {"role": role, "content": content, "pinned": pin}
        
        if pin:
            self.pinned_messages.append(message)
        else:
            self.messages.append(message)
    
    def get_context(self) -> List[dict]:
        """Get messages within sliding window plus pinned."""
        recent = self.messages[-self.window_size:]
        
        # Combine pinned + recent, remove duplicates
        context = self.pinned_messages.copy()
        for msg in recent:
            if msg not in context:
                context.append(msg)
        
        return context
    
    def pin_message(self, index: int):
        """Pin an existing message."""
        if 0 <= index < len(self.messages):
            msg = self.messages[index]
            msg["pinned"] = True
            self.pinned_messages.append(msg)


# Usage
window = SlidingWindowManager(window_size=10)

# Add messages
window.add_message("user", "My name is Alice", pin=True)  # Pin important info
window.add_message("assistant", "Nice to meet you, Alice!")
# ... many more messages ...

# Get context for next LLM call
context = window.get_context()  # Returns pinned + last 10
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: What is a context window and why is it important?**

**A:** The context window is the maximum number of tokens an LLM can process in a single request, including both input and output.

**Why important**:
- **Hard limit**: Can't exceed it, must manage content
- **Cost**: More tokens = higher API costs
- **Latency**: Longer context = slower processing
- **Design constraint**: Affects how you architect RAG, conversations, etc.

Example: GPT-4 has 128K tokens, Claude 3 has 200K tokens. A 128K window holds roughly 300 pages of text.

---

**Q2: How do you estimate token count for different content types?**

**A:** Token estimation rules of thumb:

| Content | Tokens |
|---------|--------|
| 1 English word | ~1.3 tokens |
| 1 character | ~0.25 tokens |
| 1 line of code | ~5-10 tokens |
| 1 page of text | ~400-500 tokens |
| 4 characters | ~1 token (for English) |

**More precise methods**:
- Use `tiktoken` library for OpenAI models
- Use model-specific tokenizers
- API calls often return token counts

**Note**: Non-English languages and code may have different ratios.

---

**Q3: What is the "lost in the middle" problem?**

**A:** LLMs pay less attention to information in the middle of long contexts:

- **High attention**: Beginning and end of context
- **Low attention**: Middle sections

**Impact**: Important information placed in the middle may be missed or underweighted.

**Mitigation**:
1. Place critical info at start or end
2. Repeat key information
3. Use explicit markers ("IMPORTANT:")
4. Reorder retrieved chunks strategically
5. Break into multiple passes for very long contexts

---

**Q4: How do you handle conversation history that exceeds the context window?**

**A:** Several strategies:

1. **Truncation**: Remove oldest messages, keep recent
2. **Summarization**: LLM-summarize old messages
3. **Sliding window**: Fixed window of recent messages
4. **Hierarchical**: Recent=full, older=summarized, oldest=key facts
5. **Semantic selection**: Keep most relevant past messages

**Best practice**: Combine approaches
- Pin important messages (user preferences, key decisions)
- Summarize old messages
- Keep recent N messages in full
- Budget tokens across components

---

### 🟡 MEDIUM Level

**Q5: Design a token budget allocation strategy for a RAG chatbot.**

**A:** Budget allocation for 32K context:

```
Total: 32,000 tokens
├── System prompt: 1,500 (5%)
├── RAG context: 12,000 (37%)
├── Conversation history: 8,000 (25%)
├── User message: 2,500 (8%)
└── Response reserve: 8,000 (25%)
```

**Dynamic allocation**:
```python
def allocate(total, system_len, user_len, response_reserve=0.25):
    reserved = int(total * response_reserve)
    available = total - system_len - user_len - reserved
    
    return {
        "rag": int(available * 0.55),
        "history": int(available * 0.45),
        "response": reserved
    }
```

**Adaptation rules**:
- Long user message → reduce history
- Many RAG results → summarize history
- Simple query → reduce RAG, increase history

---

**Q6: Compare truncation vs summarization for context management.**

**A:** 

| Aspect | Truncation | Summarization |
|--------|------------|---------------|
| **Speed** | Fast | Slow (LLM call) |
| **Cost** | Free | Extra API calls |
| **Information loss** | Complete loss of dropped content | Compressed but preserved |
| **Consistency** | Predictable | Variable quality |
| **Best for** | Low-importance history | Important context |

**Hybrid approach**:
```python
def manage_context(messages, budget):
    if total_tokens(messages) <= budget:
        return messages  # No action needed
    
    # Keep recent 5 messages full
    recent = messages[-5:]
    
    # Summarize older if important, else truncate
    older = messages[:-5]
    if is_important(older):
        summary = llm_summarize(older)
        return [{"role": "system", "content": f"Previous: {summary}"}] + recent
    else:
        return recent  # Just truncate
```

---

**Q7: How do you handle context windows for multi-document analysis?**

**A:** Multi-document strategies:

**Map-Reduce pattern**:
```mermaid
flowchart LR
    D1[Doc 1] --> S1[Summary 1]
    D2[Doc 2] --> S2[Summary 2]
    D3[Doc 3] --> S3[Summary 3]
    S1 & S2 & S3 --> Final[Final Analysis]
```

**Iterative refinement**:
```mermaid
flowchart TB
    D1[Doc 1] --> A1[Analysis v1]
    A1 --> |+Doc 2| A2[Analysis v2]
    A2 --> |+Doc 3| A3[Final Analysis]
```

**Implementation**:
```python
def analyze_documents(docs, question, context_limit=30000):
    if total_tokens(docs) <= context_limit:
        return analyze_all_at_once(docs, question)
    
    # Map: Analyze each document
    summaries = []
    for doc in docs:
        summary = llm_summarize(doc, question)
        summaries.append(summary)
    
    # Reduce: Combine summaries
    return llm_synthesize(summaries, question)
```

---

**Q8: How do you optimize context usage for cost efficiency?**

**A:** Cost optimization strategies:

1. **Aggressive summarization**: Compress history frequently
2. **Selective RAG**: Retrieve fewer, more relevant chunks
3. **Tiered models**: Use cheaper models for summarization
4. **Caching**: Cache common context components
5. **Smart truncation**: Remove redundant information

**Token cost tracking**:
```python
class CostTracker:
    def __init__(self, input_cost_per_1k, output_cost_per_1k):
        self.input_cost = input_cost_per_1k / 1000
        self.output_cost = output_cost_per_1k / 1000
        
    def estimate_cost(self, context_tokens, response_tokens):
        return (context_tokens * self.input_cost + 
                response_tokens * self.output_cost)
    
    def suggest_optimization(self, context_breakdown):
        # Find largest component
        largest = max(context_breakdown, key=context_breakdown.get)
        return f"Consider reducing {largest} ({context_breakdown[largest]} tokens)"
```

---

### 🔴 HARD Level

**Q9: Design a hierarchical memory system for long-running conversations.**

**A:** Hierarchical memory architecture:

```mermaid
flowchart TB
    subgraph "Memory Tiers"
        T1["Tier 1: Working Memory<br/>Last 5 messages, full text<br/>~2000 tokens"]
        T2["Tier 2: Session Summary<br/>Current session key points<br/>~500 tokens"]
        T3["Tier 3: User Profile<br/>Persistent preferences<br/>~200 tokens"]
        T4["Tier 4: Long-term Store<br/>Searchable history DB<br/>Unlimited"]
    end
    
    T1 --> |Summarize| T2
    T2 --> |Extract| T3
    T2 --> |Archive| T4
    
    Query --> T1
    Query --> |If needed| T4
```

**Implementation**:
```python
class HierarchicalMemory:
    def __init__(self):
        self.working = []  # Last N messages
        self.session_summary = ""
        self.user_profile = {}
        self.long_term = VectorStore()
    
    def add_message(self, message):
        self.working.append(message)
        
        if len(self.working) > 10:
            # Promote to session summary
            old = self.working.pop(0)
            self.update_session_summary(old)
    
    def update_session_summary(self, message):
        prompt = f"""Current summary: {self.session_summary}
        New message: {message}
        Update the summary to include key information from this message."""
        self.session_summary = llm_complete(prompt, max_tokens=500)
    
    def get_context(self, query):
        # Always include: working + session + profile
        context = {
            "working": self.working,
            "session": self.session_summary,
            "profile": self.user_profile
        }
        
        # Optionally retrieve from long-term
        if self.needs_long_term(query):
            relevant = self.long_term.search(query)
            context["retrieved"] = relevant
        
        return context
```

---

**Q10: How would you implement context management for a multi-agent system?**

**A:** Multi-agent context architecture:

```mermaid
flowchart TB
    subgraph "Orchestrator Context"
        OC[Task State<br/>Agent Outputs<br/>Decision History]
    end
    
    subgraph "Agent Contexts"
        A1C[Agent 1 Context<br/>Role + Task Slice]
        A2C[Agent 2 Context<br/>Role + Task Slice]
        A3C[Agent 3 Context<br/>Role + Task Slice]
    end
    
    subgraph "Shared Context"
        SC[Common Knowledge<br/>Constraints<br/>Goals]
    end
    
    SC --> A1C
    SC --> A2C
    SC --> A3C
    
    OC --> |Dispatch| A1C
    OC --> |Dispatch| A2C
    OC --> |Dispatch| A3C
    
    A1C --> |Result| OC
    A2C --> |Result| OC
    A3C --> |Result| OC
```

**Context isolation strategy**:
```python
class MultiAgentContextManager:
    def __init__(self, shared_context: str, context_budget: int):
        self.shared = shared_context
        self.budget = context_budget
        self.agent_outputs = {}
    
    def get_agent_context(self, agent_id: str, task: str) -> str:
        shared_tokens = count_tokens(self.shared)
        task_tokens = count_tokens(task)
        
        # Budget for agent-specific content
        agent_budget = self.budget - shared_tokens - task_tokens - 2000
        
        # Include relevant outputs from other agents
        relevant_outputs = self.get_relevant_outputs(agent_id, task, agent_budget)
        
        return f"""{self.shared}

Previous agent outputs:
{relevant_outputs}

Your task:
{task}"""
    
    def store_output(self, agent_id: str, output: str):
        # Store with summary for cross-agent reference
        summary = summarize(output, max_tokens=200)
        self.agent_outputs[agent_id] = {
            "full": output,
            "summary": summary
        }
```

---

**Q11: Design a context window strategy for processing a 1000-page document.**

**A:** Large document processing architecture:

```mermaid
flowchart TB
    subgraph "Ingestion"
        D[1000-page Doc] --> S[Split into Sections]
        S --> C[Create Chunks]
        C --> E[Embed Chunks]
        E --> I[(Vector Index)]
        S --> SUM[Create Section Summaries]
        SUM --> TOC[Document TOC/Overview]
    end
    
    subgraph "Query Processing"
        Q[Query] --> QA[Query Analysis]
        QA --> |Needs overview| TOC
        QA --> |Needs details| I
        QA --> |Complex| Multi[Multi-pass]
        
        Multi --> P1[Pass 1: Identify sections]
        P1 --> P2[Pass 2: Deep dive sections]
        P2 --> P3[Pass 3: Synthesize]
    end
```

**Implementation strategy**:
```python
class LargeDocumentProcessor:
    def __init__(self, context_limit=100000):
        self.context_limit = context_limit
        self.chunk_index = VectorStore()
        self.section_summaries = {}
        self.document_overview = ""
    
    def ingest(self, document):
        # 1. Create document overview
        self.document_overview = self.create_overview(document)
        
        # 2. Split into sections, create summaries
        sections = self.split_sections(document)
        for section in sections:
            self.section_summaries[section.id] = self.summarize(section)
            
            # 3. Chunk and index for retrieval
            chunks = self.chunk(section)
            self.chunk_index.add(chunks)
    
    def query(self, question):
        # Determine query type
        query_type = self.classify_query(question)
        
        if query_type == "overview":
            return self.answer_with_overview(question)
        elif query_type == "specific":
            return self.answer_with_retrieval(question)
        else:
            return self.multi_pass_answer(question)
    
    def multi_pass_answer(self, question):
        # Pass 1: Identify relevant sections
        relevant_sections = self.identify_sections(
            question, self.section_summaries
        )
        
        # Pass 2: Deep analysis of each section
        section_analyses = []
        for section_id in relevant_sections:
            chunks = self.chunk_index.search(
                question, 
                filter={"section_id": section_id}
            )
            analysis = self.analyze_section(question, chunks)
            section_analyses.append(analysis)
        
        # Pass 3: Synthesize
        return self.synthesize(question, section_analyses)
```

---

### 🏗️ ARCHITECT Level

**Q12: Design a context management system for a production chatbot serving millions of users.**

**A:** Production context management architecture:

```
┌─────────────────────────────────────────────────────────────┐
│         Production Context Management System                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  REQUEST LAYER                                              │
│  ├── Context budget calculator                              │
│  ├── Token counting service (cached)                        │
│  └── Priority-based allocation                              │
│                                                              │
│  CONTEXT ASSEMBLY LAYER                                     │
│  ┌────────────────────────────────────────────────────────┐│
│  │                    Context Builder                      ││
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐     ││
│  │  │ System  │ │   RAG   │ │ History │ │  User   │     ││
│  │  │ Prompt  │ │ Context │ │ Manager │ │ Message │     ││
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘     ││
│  │       └───────────┴──────────┴───────────┘           ││
│  │                       │                               ││
│  │              [Budget Enforcer]                        ││
│  │                       │                               ││
│  │              [Final Context]                          ││
│  └────────────────────────────────────────────────────────┘│
│                                                              │
│  STORAGE LAYER                                              │
│  ├── Redis: Active session context (TTL: 30min)            │
│  ├── DynamoDB: Session summaries (TTL: 24hr)               │
│  └── S3/DB: Long-term history (persistent)                 │
│                                                              │
│  OPTIMIZATION LAYER                                         │
│  ├── Background summarization workers                       │
│  ├── Context compression pipeline                           │
│  └── Token count cache (LRU)                               │
│                                                              │
│  MONITORING                                                 │
│  ├── Token usage per user/session                          │
│  ├── Context truncation events                             │
│  ├── Summarization quality metrics                         │
│  └── Cost attribution                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Scaling considerations**:
- Async summarization to not block requests
- Token counting cache for repeated content
- Tiered storage based on recency
- Background jobs for history maintenance

---

**Q13: How would you implement adaptive context management that learns from user interactions?**

**A:** Adaptive context system:

```mermaid
flowchart TB
    subgraph "Feedback Collection"
        U[User Interactions] --> F1[Explicit Feedback]
        U --> F2[Implicit Signals]
        F1 --> |Ratings| FC[Feedback Collector]
        F2 --> |Engagement, Follow-ups| FC
    end
    
    subgraph "Learning Pipeline"
        FC --> A[Analyze Patterns]
        A --> L[Learn Preferences]
        L --> M[Update Models]
    end
    
    subgraph "Adaptive Strategies"
        M --> S1[Context Length Preference]
        M --> S2[History Importance Weights]
        M --> S3[RAG vs Memory Balance]
        M --> S4[Summarization Aggressiveness]
    end
    
    subgraph "Application"
        S1 & S2 & S3 & S4 --> CM[Context Manager]
        CM --> |Personalized| CTX[User Context]
    end
```

**Implementation**:
```python
class AdaptiveContextManager:
    def __init__(self):
        self.user_preferences = UserPreferenceStore()
        self.feedback_analyzer = FeedbackAnalyzer()
    
    def get_context_strategy(self, user_id: str) -> dict:
        """Get personalized context strategy for user."""
        prefs = self.user_preferences.get(user_id)
        
        return {
            "history_weight": prefs.get("history_weight", 0.3),
            "rag_weight": prefs.get("rag_weight", 0.4),
            "summarization_threshold": prefs.get("sum_threshold", 10),
            "context_length_preference": prefs.get("length", "medium")
        }
    
    def record_feedback(self, user_id: str, context_used: dict, 
                        outcome: str, signals: dict):
        """Learn from interaction outcome."""
        self.feedback_analyzer.record({
            "user_id": user_id,
            "context": context_used,
            "outcome": outcome,  # "success", "clarification_needed", "wrong"
            "signals": signals   # engagement time, follow-up questions, etc.
        })
    
    def update_preferences(self, user_id: str):
        """Update user preferences based on accumulated feedback."""
        feedback = self.feedback_analyzer.get_user_feedback(user_id)
        
        # Analyze what context configurations led to success
        successful = [f for f in feedback if f["outcome"] == "success"]
        
        if len(successful) > 10:
            # Learn optimal settings
            optimal = self.feedback_analyzer.find_optimal_settings(successful)
            self.user_preferences.update(user_id, optimal)
```

**Adaptive behaviors**:
1. Users who ask follow-ups → increase history weight
2. Users who reference documents → increase RAG weight
3. Users who prefer concise answers → aggressive summarization
4. Users who need context → longer history window
