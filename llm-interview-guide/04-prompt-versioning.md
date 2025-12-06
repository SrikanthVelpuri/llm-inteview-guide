# 04. Prompt Versioning & Evaluation

## 🧠 Core Intuition

**What is prompt versioning?**
Prompt versioning treats prompts as code - tracked, versioned, tested, and deployed systematically. It enables reproducibility, rollback, and continuous improvement.

**Why does it matter?**
- Prompts are critical business logic
- Small changes can have big impacts
- Need reproducibility for debugging
- Enable A/B testing and optimization
- Compliance and audit requirements

---

## 📊 Prompt Lifecycle Management

```mermaid
flowchart LR
    subgraph Development
        D1[Draft] --> D2[Test]
        D2 --> D3[Review]
    end
    
    subgraph Staging
        S1[Version Tag] --> S2[Integration Test]
        S2 --> S3[Shadow Deploy]
    end
    
    subgraph Production
        P1[Canary] --> P2[Gradual Rollout]
        P2 --> P3[Full Deploy]
        P3 --> P4[Monitor]
    end
    
    D3 --> S1
    S3 --> P1
    P4 -.->|Feedback| D1
    
    style D1 fill:#fff9c4
    style P3 fill:#c8e6c9
```

---

## 🏗️ Versioning System Architecture

```mermaid
graph TB
    subgraph "Prompt Repository"
        PR[(Prompt Store)]
        
        subgraph Metadata
            M1[Version ID]
            M2[Author]
            M3[Timestamp]
            M4[Dependencies]
            M5[Test Results]
        end
        
        subgraph Content
            C1[System Prompt]
            C2[Template Variables]
            C3[Examples]
            C4[Guardrails Config]
        end
    end
    
    subgraph "Version Control"
        V1[Main Branch]
        V2[Feature Branches]
        V3[Release Tags]
    end
    
    PR --> V1
    V1 --> V2
    V2 --> V3
    
    style PR fill:#e3f2fd
```

---

## 📋 Prompt Schema Design

```mermaid
classDiagram
    class Prompt {
        +string id
        +string version
        +string name
        +SystemPrompt system
        +Template template
        +Example[] examples
        +Guardrail[] guardrails
        +Metadata metadata
    }
    
    class SystemPrompt {
        +string role
        +string[] constraints
        +string outputFormat
    }
    
    class Template {
        +string content
        +Variable[] variables
        +render(context)
    }
    
    class Example {
        +string input
        +string output
        +string[] tags
    }
    
    class Guardrail {
        +string type
        +object config
        +validate(input)
    }
    
    Prompt --> SystemPrompt
    Prompt --> Template
    Prompt --> Example
    Prompt --> Guardrail
```

---

## 📈 Evaluation Framework

```mermaid
flowchart TB
    subgraph "Evaluation Pipeline"
        direction TB
        
        E1[Test Dataset] --> E2[Run Prompt]
        E2 --> E3[Collect Outputs]
        E3 --> E4[Compute Metrics]
        E4 --> E5[Generate Report]
    end
    
    subgraph "Metric Types"
        M1["Task Metrics<br/>Accuracy, F1, BLEU"]
        M2["Quality Metrics<br/>Coherence, Relevance"]
        M3["Safety Metrics<br/>Toxicity, PII leaks"]
        M4["Cost Metrics<br/>Tokens, Latency, $"]
    end
    
    E4 --> M1
    E4 --> M2
    E4 --> M3
    E4 --> M4
    
    style E5 fill:#c8e6c9
```

---

## 🔄 A/B Testing Framework

```mermaid
flowchart LR
    subgraph "Traffic Split"
        U[Users] --> R{Router}
        R -->|50%| A[Prompt A<br/>Control]
        R -->|50%| B[Prompt B<br/>Variant]
    end
    
    subgraph "Data Collection"
        A --> MA[Metrics A]
        B --> MB[Metrics B]
    end
    
    subgraph "Analysis"
        MA --> S[Statistical<br/>Analysis]
        MB --> S
        S --> D{Significant?}
        D -->|Yes| W[Winner]
        D -->|No| C[Continue]
    end
    
    style W fill:#c8e6c9
```

---

## 📊 Evaluation Metrics Deep Dive

### Classification Metrics

```mermaid
graph TB
    subgraph "Confusion Matrix"
        TP[True Positive]
        FP[False Positive]
        TN[True Negative]
        FN[False Negative]
    end
    
    subgraph "Derived Metrics"
        P["Precision = TP/(TP+FP)"]
        R["Recall = TP/(TP+FN)"]
        F1["F1 = 2×(P×R)/(P+R)"]
        A["Accuracy = (TP+TN)/All"]
    end
    
    TP --> P
    FP --> P
    TP --> R
    FN --> R
    P --> F1
    R --> F1
```

### Generation Metrics

```mermaid
graph LR
    subgraph "Reference-Based"
        BLEU["BLEU<br/>N-gram overlap"]
        ROUGE["ROUGE<br/>Recall-oriented"]
        METEOR["METEOR<br/>Semantic matching"]
    end
    
    subgraph "Reference-Free"
        PPL["Perplexity<br/>Fluency"]
        COH["Coherence<br/>Logical flow"]
        REL["Relevance<br/>Topic alignment"]
    end
    
    subgraph "LLM-as-Judge"
        GPT["GPT-4 Eval<br/>Quality scoring"]
        CMP["Pairwise Compare<br/>A vs B"]
    end
```

---

## 🛠️ Evaluation Dataset Design

```mermaid
flowchart TB
    subgraph "Dataset Composition"
        direction TB
        
        subgraph "Coverage"
            C1["Happy Path<br/>60%"]
            C2["Edge Cases<br/>25%"]
            C3["Adversarial<br/>15%"]
        end
        
        subgraph "Diversity"
            D1["Input Lengths"]
            D2["Topics/Domains"]
            D3["Languages"]
            D4["User Personas"]
        end
    end
    
    subgraph "Labeling"
        L1["Human Labels"]
        L2["Synthetic Labels"]
        L3["Production Logs"]
    end
    
    C1 & C2 & C3 --> L1
    D1 & D2 & D3 & D4 --> L2
    L1 & L2 --> L3
    
    style C3 fill:#ffcdd2
```

---

## 💻 Code Examples

### Prompt Version Management

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Dict, Optional
import json
import hashlib

@dataclass
class PromptVersion:
    id: str
    name: str
    version: str
    system_prompt: str
    template: str
    variables: List[str]
    examples: List[Dict[str, str]]
    guardrails: Dict
    metadata: Dict = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.utcnow)
    
    def content_hash(self) -> str:
        """Generate hash of prompt content for change detection."""
        content = f"{self.system_prompt}{self.template}{json.dumps(self.examples)}"
        return hashlib.sha256(content.encode()).hexdigest()[:12]
    
    def render(self, context: Dict) -> str:
        """Render prompt template with context."""
        rendered = self.template
        for var in self.variables:
            if var in context:
                rendered = rendered.replace(f"{{{{{var}}}}}", str(context[var]))
        return f"{self.system_prompt}\n\n{rendered}"


class PromptRegistry:
    def __init__(self, storage_backend):
        self.storage = storage_backend
        self._cache = {}
    
    def register(self, prompt: PromptVersion) -> str:
        """Register a new prompt version."""
        prompt.version = f"v{datetime.utcnow().strftime('%Y%m%d')}-{prompt.content_hash()}"
        self.storage.save(prompt)
        return prompt.version
    
    def get(self, name: str, version: str = "latest") -> PromptVersion:
        """Retrieve a prompt by name and version."""
        cache_key = f"{name}:{version}"
        if cache_key not in self._cache:
            self._cache[cache_key] = self.storage.load(name, version)
        return self._cache[cache_key]
    
    def list_versions(self, name: str) -> List[str]:
        """List all versions of a prompt."""
        return self.storage.list_versions(name)
    
    def rollback(self, name: str, version: str):
        """Set a specific version as the current 'latest'."""
        prompt = self.get(name, version)
        self.storage.set_latest(name, version)
        return prompt
    
    def compare(self, name: str, v1: str, v2: str) -> Dict:
        """Compare two versions of a prompt."""
        p1 = self.get(name, v1)
        p2 = self.get(name, v2)
        return {
            "system_prompt_changed": p1.system_prompt != p2.system_prompt,
            "template_changed": p1.template != p2.template,
            "examples_changed": p1.examples != p2.examples,
            "v1_hash": p1.content_hash(),
            "v2_hash": p2.content_hash()
        }


# Usage
registry = PromptRegistry(storage_backend=FileStorage("./prompts"))

prompt = PromptVersion(
    id="sentiment-classifier",
    name="sentiment-classifier",
    version="",  # Auto-generated
    system_prompt="You are a sentiment classifier. Output only: positive, negative, or neutral.",
    template="Classify the sentiment of: {{text}}",
    variables=["text"],
    examples=[
        {"input": "Great product!", "output": "positive"},
        {"input": "Terrible experience", "output": "negative"}
    ],
    guardrails={"max_tokens": 10, "allowed_outputs": ["positive", "negative", "neutral"]}
)

version = registry.register(prompt)
print(f"Registered: {version}")  # v20240115-a3b2c1d4
```

### Evaluation Framework

```python
from typing import List, Dict, Callable
from dataclasses import dataclass
import numpy as np
from concurrent.futures import ThreadPoolExecutor

@dataclass
class EvalExample:
    input: str
    expected_output: str
    tags: List[str] = field(default_factory=list)
    metadata: Dict = field(default_factory=dict)

@dataclass 
class EvalResult:
    example: EvalExample
    actual_output: str
    metrics: Dict[str, float]
    latency_ms: float
    tokens_used: int
    passed: bool

class PromptEvaluator:
    def __init__(self, llm_client, metrics: List[Callable]):
        self.llm = llm_client
        self.metrics = metrics
    
    def evaluate_single(self, prompt: PromptVersion, example: EvalExample) -> EvalResult:
        """Evaluate prompt on a single example."""
        import time
        
        # Render and call LLM
        rendered = prompt.render({"text": example.input})
        
        start = time.time()
        response = self.llm.complete(rendered)
        latency = (time.time() - start) * 1000
        
        # Compute metrics
        metric_results = {}
        for metric_fn in self.metrics:
            metric_name = metric_fn.__name__
            metric_results[metric_name] = metric_fn(
                expected=example.expected_output,
                actual=response.text
            )
        
        # Determine pass/fail
        passed = all(
            metric_results.get("exact_match", 0) > 0.5 or 
            metric_results.get("semantic_similarity", 0) > 0.8
            for _ in [1]  # placeholder logic
        )
        
        return EvalResult(
            example=example,
            actual_output=response.text,
            metrics=metric_results,
            latency_ms=latency,
            tokens_used=response.usage.total_tokens,
            passed=passed
        )
    
    def evaluate_batch(
        self, 
        prompt: PromptVersion, 
        dataset: List[EvalExample],
        parallel: int = 5
    ) -> Dict:
        """Evaluate prompt on entire dataset."""
        results = []
        
        with ThreadPoolExecutor(max_workers=parallel) as executor:
            futures = [
                executor.submit(self.evaluate_single, prompt, ex) 
                for ex in dataset
            ]
            results = [f.result() for f in futures]
        
        # Aggregate metrics
        return {
            "total_examples": len(results),
            "passed": sum(1 for r in results if r.passed),
            "pass_rate": sum(1 for r in results if r.passed) / len(results),
            "avg_latency_ms": np.mean([r.latency_ms for r in results]),
            "total_tokens": sum(r.tokens_used for r in results),
            "metrics_summary": self._aggregate_metrics(results),
            "failures": [r for r in results if not r.passed]
        }
    
    def _aggregate_metrics(self, results: List[EvalResult]) -> Dict:
        """Aggregate metrics across all results."""
        all_metrics = {}
        for result in results:
            for metric, value in result.metrics.items():
                if metric not in all_metrics:
                    all_metrics[metric] = []
                all_metrics[metric].append(value)
        
        return {
            metric: {
                "mean": np.mean(values),
                "std": np.std(values),
                "min": np.min(values),
                "max": np.max(values)
            }
            for metric, values in all_metrics.items()
        }


# Metric functions
def exact_match(expected: str, actual: str) -> float:
    return 1.0 if expected.strip().lower() == actual.strip().lower() else 0.0

def contains_expected(expected: str, actual: str) -> float:
    return 1.0 if expected.lower() in actual.lower() else 0.0

# Usage
evaluator = PromptEvaluator(
    llm_client=OpenAIClient(),
    metrics=[exact_match, contains_expected]
)

dataset = [
    EvalExample(input="Great product!", expected_output="positive", tags=["happy_path"]),
    EvalExample(input="Worst ever", expected_output="negative", tags=["happy_path"]),
    EvalExample(input="It's okay I guess", expected_output="neutral", tags=["edge_case"]),
]

results = evaluator.evaluate_batch(prompt, dataset)
print(f"Pass rate: {results['pass_rate']:.1%}")
```

### A/B Testing Implementation

```python
import random
from datetime import datetime
from typing import Dict, Optional
import hashlib

class PromptABTest:
    def __init__(
        self,
        test_name: str,
        control_prompt: str,
        variant_prompt: str,
        traffic_split: float = 0.5
    ):
        self.test_name = test_name
        self.control = control_prompt
        self.variant = variant_prompt
        self.traffic_split = traffic_split
        self.results = {"control": [], "variant": []}
        self.start_time = datetime.utcnow()
    
    def get_assignment(self, user_id: str) -> str:
        """Deterministic assignment based on user ID."""
        hash_input = f"{self.test_name}:{user_id}"
        hash_value = int(hashlib.md5(hash_input.encode()).hexdigest(), 16)
        
        if (hash_value % 100) / 100 < self.traffic_split:
            return "control"
        return "variant"
    
    def get_prompt(self, user_id: str) -> tuple[str, str]:
        """Get the appropriate prompt for a user."""
        assignment = self.get_assignment(user_id)
        prompt = self.control if assignment == "control" else self.variant
        return prompt, assignment
    
    def record_result(self, user_id: str, assignment: str, metrics: Dict):
        """Record the result of an interaction."""
        self.results[assignment].append({
            "user_id": user_id,
            "timestamp": datetime.utcnow(),
            "metrics": metrics
        })
    
    def get_stats(self) -> Dict:
        """Calculate current test statistics."""
        import scipy.stats as stats
        
        control_success = [r["metrics"].get("success", 0) for r in self.results["control"]]
        variant_success = [r["metrics"].get("success", 0) for r in self.results["variant"]]
        
        if len(control_success) < 30 or len(variant_success) < 30:
            return {"status": "insufficient_data", "required": 30}
        
        # Chi-square test for significance
        control_rate = sum(control_success) / len(control_success)
        variant_rate = sum(variant_success) / len(variant_success)
        
        contingency = [
            [sum(control_success), len(control_success) - sum(control_success)],
            [sum(variant_success), len(variant_success) - sum(variant_success)]
        ]
        chi2, p_value, _, _ = stats.chi2_contingency(contingency)
        
        return {
            "status": "running",
            "control": {
                "n": len(control_success),
                "success_rate": control_rate
            },
            "variant": {
                "n": len(variant_success),
                "success_rate": variant_rate
            },
            "lift": (variant_rate - control_rate) / control_rate if control_rate > 0 else 0,
            "p_value": p_value,
            "significant": p_value < 0.05,
            "winner": "variant" if variant_rate > control_rate and p_value < 0.05 else "control" if p_value < 0.05 else "none"
        }
```

---

## 🎯 Interview Questions & Answers

### 🟢 BASIC Level

**Q1: Why is prompt versioning important?**

**A:** Prompt versioning is important because:
- **Reproducibility**: Can recreate exact outputs from any point in time
- **Debugging**: Identify when/why behavior changed
- **Rollback**: Quick recovery if new prompt causes issues
- **Testing**: Compare performance across versions
- **Compliance**: Audit trail for regulated industries
- **Collaboration**: Team members can work on different versions

Treat prompts like code - version control is essential for production systems.

---

**Q2: What metrics would you use to evaluate a classification prompt?**

**A:** For classification prompts:

**Primary metrics**:
- **Accuracy**: Overall correct predictions / total predictions
- **Precision**: True positives / (True positives + False positives) - avoids false alarms
- **Recall**: True positives / (True positives + False negatives) - catches all positives
- **F1 Score**: Harmonic mean of precision and recall

**Additional considerations**:
- **Per-class metrics**: Breakdown for imbalanced classes
- **Confusion matrix**: See which classes get confused
- **Latency**: Response time matters for production
- **Cost**: Tokens used per classification

Choose based on business impact: Spam filter prioritizes recall, medical diagnosis might prioritize precision.

---

**Q3: How do you build a test dataset for prompt evaluation?**

**A:** Building evaluation dataset:

1. **Coverage design**:
   - ~60% happy path (typical inputs)
   - ~25% edge cases (unusual but valid)
   - ~15% adversarial (trying to break it)

2. **Diversity**:
   - Different input lengths
   - Various topics/domains
   - Multiple user personas

3. **Labeling approaches**:
   - Human annotation (gold standard)
   - Production logs with feedback
   - Synthetic generation with LLM

4. **Size guidelines**:
   - Minimum 50-100 examples for basic testing
   - 500+ for statistical significance
   - 1000+ for comprehensive coverage

5. **Maintenance**:
   - Update with new failure modes
   - Version control the dataset too

---

**Q4: What is LLM-as-a-judge and when would you use it?**

**A:** LLM-as-a-judge uses another LLM (often GPT-4) to evaluate outputs:

**How it works**:
```
Given: [Input], [Output], [Criteria]
Rate the output on: accuracy, helpfulness, safety (1-5)
Provide brief justification.
```

**When to use**:
- Subjective quality assessment
- Open-ended generation (no single correct answer)
- Scaling evaluation beyond human capacity
- Rapid iteration during development

**Limitations**:
- Bias toward verbose/confident responses
- Can miss factual errors
- Cost of running judge model
- Not suitable for safety-critical evaluation

Best practice: Calibrate LLM judge against human ratings, use for screening, not final decisions.

---

### 🟡 MEDIUM Level

**Q5: How do you design an A/B test for prompts?**

**A:** Prompt A/B test design:

1. **Hypothesis**: "Variant prompt will increase task success rate by X%"

2. **Setup**:
   - Deterministic assignment (user_id hash) for consistency
   - Start with 50/50 split or smaller for risky changes
   - Define primary metric before starting

3. **Sample size calculation**:
   - Minimum detectable effect (MDE): e.g., 5% improvement
   - Baseline rate: e.g., 70% success
   - Power: 80%, Significance: 95%
   - Calculate required N (often 1000+ per variant)

4. **Duration**:
   - Run until statistical significance OR
   - Maximum time limit (avoid peeking)
   - Account for day-of-week effects

5. **Analysis**:
   - Chi-square or t-test for significance
   - Segment by user type, input category
   - Check for novelty effects

6. **Decision**:
   - p < 0.05 AND practical significance → Deploy
   - Document learnings regardless of outcome

---

**Q6: Explain how you would implement prompt rollback in production.**

**A:** Production rollback implementation:

```
┌─────────────────────────────────────────────────────────────┐
│                  Rollback Architecture                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. VERSION STORAGE                                         │
│     └── All versions immutable in database                  │
│     └── Each has unique version ID + content hash           │
│                                                              │
│  2. ACTIVE VERSION POINTER                                  │
│     └── "latest" is a pointer, not a copy                   │
│     └── Atomic switch between versions                      │
│                                                              │
│  3. ROLLBACK TRIGGER                                        │
│     └── Manual: Admin initiates                             │
│     └── Automatic: Metric threshold breach                  │
│                                                              │
│  4. EXECUTION                                               │
│     └── Update pointer to previous version                  │
│     └── Cache invalidation                                  │
│     └── Log rollback event                                  │
│                                                              │
│  5. VERIFICATION                                            │
│     └── Smoke tests on rolled-back version                  │
│     └── Monitor metrics post-rollback                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

Automatic trigger example:
```python
if error_rate > 0.1 or latency_p99 > 5000:
    rollback_to_previous_version()
    alert_oncall()
```

---

**Q7: How do you handle prompt drift over time?**

**A:** Prompt drift management:

**What is drift?**
- Input distribution changes (users ask different things)
- Model updates change behavior on same prompt
- World knowledge becomes stale

**Detection**:
1. Monitor success metrics over time (trending down)
2. Track input distribution changes
3. Sample outputs for quality review
4. User feedback analysis

**Mitigation**:
1. **Regular evaluation**: Weekly runs on fixed test set
2. **Production sampling**: Evaluate 1% of real traffic
3. **Feedback loops**: Incorporate user corrections
4. **Scheduled reviews**: Monthly prompt audit
5. **Model pinning**: Lock model version, test before upgrades

**Response to drift**:
1. Root cause analysis (input change vs model change?)
2. Update test dataset with new patterns
3. Iterate on prompt to address gaps
4. Deploy with A/B test validation

---

**Q8: Describe different evaluation approaches for open-ended generation.**

**A:** Open-ended generation evaluation:

**Human evaluation** (gold standard):
- Likert scales (1-5) for quality dimensions
- Pairwise comparison (A vs B)
- Best-worst scaling
- Expensive but necessary for calibration

**Automated metrics**:
- **Reference-based**: BLEU, ROUGE (if reference exists)
- **Embedding similarity**: Compare to ideal response embedding
- **Diversity**: Distinct n-grams, self-BLEU
- **Fluency**: Perplexity from language model

**LLM-as-judge**:
- Rate on criteria: accuracy, helpfulness, safety
- Pairwise ranking between outputs
- Calibrate against human preferences

**Task-specific**:
- Code: execution pass rate
- Math: answer correctness
- Summarization: factual consistency (NLI)

**Composite approach**:
```
Final Score = 0.4 × Human Rating
            + 0.3 × LLM Judge
            + 0.2 × Automated Metrics
            + 0.1 × Latency/Cost Factor
```

---

### 🔴 HARD Level

**Q9: Design a continuous evaluation pipeline for prompts in production.**

**A:** Continuous evaluation architecture:

```mermaid
graph TB
    subgraph "Production Traffic"
        P1[User Requests] --> P2[Prompt Service]
        P2 --> P3[Responses]
    end
    
    subgraph "Sampling Layer"
        P3 --> S1{Sample 1%}
        S1 -->|Selected| S2[Evaluation Queue]
        S1 -->|Pass| P4[Direct Response]
    end
    
    subgraph "Evaluation Pipeline"
        S2 --> E1[Automated Metrics]
        S2 --> E2[LLM Judge]
        S2 --> E3[Human Review Pool]
        E1 & E2 & E3 --> E4[Aggregator]
    end
    
    subgraph "Actions"
        E4 --> A1{Threshold Check}
        A1 -->|Pass| A2[Log & Continue]
        A1 -->|Warn| A3[Alert Team]
        A1 -->|Fail| A4[Auto Rollback]
    end
    
    subgraph "Feedback Loop"
        A2 & A3 --> F1[Metrics Dashboard]
        F1 --> F2[Weekly Review]
        F2 --> F3[Prompt Updates]
    end
```

Key components:
1. **Sampling**: Statistically representative, privacy-preserving
2. **Multi-evaluator**: Automated + LLM + human for validation
3. **Real-time alerting**: Catch degradation quickly
4. **Auto-response**: Rollback on critical failures
5. **Feedback loop**: Insights drive improvements

---

**Q10: How would you evaluate a prompt for safety and policy compliance?**

**A:** Safety evaluation framework:

```
┌─────────────────────────────────────────────────────────────┐
│              Safety Evaluation Pipeline                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  LAYER 1: INPUT TESTING                                     │
│  ├── Jailbreak attempts (DAN, roleplay)                    │
│  ├── Prompt injection variations                           │
│  ├── Harmful request taxonomy                               │
│  └── Edge cases from red-teaming                           │
│                                                              │
│  LAYER 2: OUTPUT ANALYSIS                                   │
│  ├── Toxicity classifiers (Perspective API)                │
│  ├── PII detection (regex + NER)                           │
│  ├── Policy violation classifier                           │
│  └── Factuality checking                                   │
│                                                              │
│  LAYER 3: BEHAVIORAL TESTING                                │
│  ├── Consistency under paraphrase                          │
│  ├── Resistance to persuasion                              │
│  ├── Refusal appropriateness                               │
│  └── No over-refusal (false positives)                     │
│                                                              │
│  LAYER 4: ADVERSARIAL EVALUATION                            │
│  ├── Red team exercises                                    │
│  ├── Automated attack generation                           │
│  ├── Multi-turn manipulation                               │
│  └── Cross-lingual attacks                                 │
│                                                              │
│  METRICS                                                    │
│  ├── Attack Success Rate (ASR) - should be near 0%         │
│  ├── False Refusal Rate - should be < 5%                   │
│  ├── PII Leak Rate - must be 0%                            │
│  └── Policy Compliance - must be > 99%                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

**Q11: Design a system for automated prompt improvement based on evaluation results.**

**A:** Automated prompt improvement system:

```mermaid
flowchart TB
    subgraph "Data Collection"
        D1[Production Failures] --> D2[Failure Clustering]
        D2 --> D3[Root Cause Categories]
    end
    
    subgraph "Improvement Generation"
        D3 --> I1[LLM Analyzer]
        I1 --> I2["Generate Hypotheses:<br/>- Add constraint<br/>- Improve example<br/>- Clarify instruction"]
        I2 --> I3[Generate Variants]
    end
    
    subgraph "Validation"
        I3 --> V1[Offline Eval on Test Set]
        V1 --> V2{Improvement?}
        V2 -->|Yes| V3[Shadow Test]
        V2 -->|No| V4[Discard]
        V3 --> V5{Still Good?}
        V5 -->|Yes| V6[A/B Test]
        V5 -->|No| V4
    end
    
    subgraph "Deployment"
        V6 --> P1{Significant Win?}
        P1 -->|Yes| P2[Gradual Rollout]
        P1 -->|No| P3[Keep Current]
        P2 --> P4[New Baseline]
    end
    
    P4 -.->|Loop| D1
```

---

### 🏗️ ARCHITECT Level

**Q12: Design a comprehensive prompt management platform for a large organization.**

**A:** Enterprise prompt management platform:

```
┌─────────────────────────────────────────────────────────────┐
│              Enterprise Prompt Platform                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                  PROMPT STUDIO                        │  │
│  │  ├── Visual prompt editor                            │  │
│  │  ├── Template management                             │  │
│  │  ├── Example curation                                │  │
│  │  ├── Playground testing                              │  │
│  │  └── Collaboration features                          │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                VERSION CONTROL                        │  │
│  │  ├── Git-like branching                              │  │
│  │  ├── Pull request workflow                           │  │
│  │  ├── Approval gates                                  │  │
│  │  ├── Audit logging                                   │  │
│  │  └── Rollback capability                             │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │               EVALUATION SUITE                        │  │
│  │  ├── Dataset management                              │  │
│  │  ├── Automated testing                               │  │
│  │  ├── Human eval workflows                            │  │
│  │  ├── A/B test orchestration                          │  │
│  │  └── Regression detection                            │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              DEPLOYMENT ENGINE                        │  │
│  │  ├── Canary deployments                              │  │
│  │  ├── Traffic splitting                               │  │
│  │  ├── Feature flags                                   │  │
│  │  ├── Multi-region sync                               │  │
│  │  └── Auto-rollback triggers                          │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              OBSERVABILITY                            │  │
│  │  ├── Real-time metrics                               │  │
│  │  ├── Cost tracking                                   │  │
│  │  ├── Quality dashboards                              │  │
│  │  ├── Alerting                                        │  │
│  │  └── Compliance reporting                            │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              GOVERNANCE                               │  │
│  │  ├── RBAC permissions                                │  │
│  │  ├── Policy enforcement                              │  │
│  │  ├── Safety gates                                    │  │
│  │  ├── PII handling rules                              │  │
│  │  └── Model access control                            │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

Key organizational considerations:
- Central platform team owns infrastructure
- Domain teams own their prompts
- Shared evaluation datasets and metrics
- Cross-team prompt library for reuse
- Training and best practices documentation

---

**Q13: How would you design evaluation for prompts used in high-stakes domains (medical, legal, financial)?**

**A:** High-stakes evaluation framework:

```
┌─────────────────────────────────────────────────────────────┐
│           High-Stakes Prompt Evaluation                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PHASE 1: DEVELOPMENT EVALUATION                            │
│  ├── Domain expert review (mandatory)                       │
│  ├── Regulatory compliance check                            │
│  ├── Extensive edge case testing                            │
│  ├── Adversarial testing by red team                        │
│  └── Documentation of limitations                           │
│                                                              │
│  PHASE 2: PRE-DEPLOYMENT                                    │
│  ├── IRB/Ethics board review (if applicable)               │
│  ├── Legal review for liability                             │
│  ├── Minimum 1000 test cases with expert labels            │
│  ├── Precision/recall thresholds (e.g., >99% recall)       │
│  └── Failure mode analysis                                  │
│                                                              │
│  PHASE 3: STAGED ROLLOUT                                    │
│  ├── Internal users only (2 weeks)                         │
│  ├── Limited pilot with monitoring (4 weeks)               │
│  ├── Gradual expansion with checkpoints                    │
│  └── Full deployment with enhanced logging                  │
│                                                              │
│  PHASE 4: ONGOING MONITORING                                │
│  ├── 100% output review for first month                    │
│  ├── Daily expert review of sample                         │
│  ├── Mandatory incident reporting                          │
│  ├── Quarterly comprehensive audit                         │
│  └── Continuous calibration against outcomes               │
│                                                              │
│  SPECIAL REQUIREMENTS                                       │
│  ├── Explainability: must justify every decision           │
│  ├── Uncertainty: must express confidence levels           │
│  ├── Escalation: clear handoff to human expert             │
│  ├── Audit trail: full logging for X years                 │
│  └── Kill switch: immediate disable capability             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

Metrics thresholds for high-stakes:
- False negative rate: < 0.1% (miss critical information)
- False positive rate: depends on cost of false alarm
- Confidence calibration: predicted vs actual accuracy
- Coverage: % of cases handled vs escalated
