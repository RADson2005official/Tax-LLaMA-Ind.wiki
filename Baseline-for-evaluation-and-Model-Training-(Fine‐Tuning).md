
# 1. System Architecture

This project implements a domain-specific Large Language Model pipeline tailored for the Indian Legal System (Income Tax Act, 1961). The architecture follows a **Retrieval-Augmented Fine-Tuning (RAFT)** approach, combining structured knowledge extraction with parameter-efficient fine-tuning.

### High-Level Data Flow

```mermaid
graph TD
    subgraph "Data Ingestion & Structuring"
        Web[Indian Kanoon Source] -->|fetch_act.py| Raw[Raw HTML Data]
        Raw -->|parser.py| LDOM[Legal Document Object Model]
        LDOM -->|kg_builder.py| KG[Knowledge Graph]
    end

    subgraph "Knowledge Engineering"
        KG --> Nodes[Nodes: Sections/Terms]
        KG --> Edges[Edges: Citations/Definitions]
        Nodes & Edges -->|Graph Traversal| Context[Contextualized Training Data]
    end

    subgraph "Model Training (QLoRA)"
        Context -->|Tokenization| Dataset[Instruction Dataset]
        Base[LLaMA-2-7b / TinyLlama] -->|Frozen Weights| Model
        Dataset -->|LoRA Adapters| Model
        Model -->|Gradient Descent| FineTuned[Tax-LLaMA-Ind Adapter]
    end

    style Web fill:#f9f,stroke:#333,stroke-width:2px
    style FineTuned fill:#bbf,stroke:#333,stroke-width:2px
```

---

# 2. Research Methodology

### A. The "Hallucination" Problem in Law
Standard LLMs (like GPT-4 or base LLaMA) often hallucinate legal citations. For example, citing *Section 80C* for business deductions instead of *Section 37*.
*   **Hypothesis:** Injecting structural knowledge (Knowledge Graph) into the training data reduces citation errors compared to raw text training.

### B. Knowledge Graph Schema
We treat the Income Tax Act not as a flat text, but as a directed graph.

*   **Nodes:**
    *   `Statute`: Represents a Section (e.g., "Section 10").
    *   `Concept`: Represents a defined term (e.g., "Assessment Year").
*   **Edges:**
    *   `CITES`: Explicit reference (e.g., Section 10 *cites* Section 14).
    *   `DEFINES`: Definition extraction (e.g., Section 2 *defines* "Person").
    *   `PROVISO_TO`: Hierarchical relationship for exceptions.

**Graph Visualization Concept:**
```mermaid
graph LR
    S10((Section 10)) -- DEFINES --> T_Income[Term: Total Income]
    S10 -- REFERENCES --> S14((Section 14))
    S80C((Section 80C)) -- AMENDS --> S10
    Proviso1[Proviso 1] -- EXCEPTION_TO --> S10
```

### C. Metamorphic Testing Protocol
Unlike standard software testing, we cannot easily assert "correctness" for generative AI. We use **Metamorphic Testing** to check for consistency.

*   **Relation:** *Inclusion*
*   **Logic:** If the model retrieves Section X for query $Q$, it must still retrieve Section X for query $Q + Noise$.
*   **Implementation:** See metamorphic_relations.py.

---

# 3. Technical Implementation Details

### 1. Finite State Parsing (parser.py)
We do not use standard HTML parsers alone. We implement a **Finite State Machine (FSM)** to handle the unique structure of Indian statutes.

*   **States:** `MAIN_TEXT`, `PROVISO`, `EXPLANATION`.
*   **Transition Logic:**
    *   Detects keywords like *"Provided that"* to switch state to `PROVISO`.
    *   Detects *"Explanation.-"* to switch state to `EXPLANATION`.
*   **Benefit:** This allows the model to distinguish between the *general rule* and the *exception* (Proviso) during training.

### 2. QLoRA Fine-Tuning Configuration (finetune.py)
To train on consumer hardware (e.g., T4 or RTX 3060), we use **QLoRA (Quantized Low-Rank Adaptation)**.

| Parameter | Value | Reason |
| :--- | :--- | :--- |
| **Quantization** | 4-bit (NF4) | Reduces VRAM usage by ~75%. |
| **LoRA Rank (r)** | 64 | High rank needed for complex legal language reasoning. |
| **Alpha** | 16 | Scaling factor for adapter weights. |
| **Target Modules** | `q_proj`, `v_proj` | We target attention layers specifically to learn citation patterns. |

### 3. Evaluation Metrics
We move beyond BLEU/ROUGE scores, which are insufficient for law.

1.  **Citation Recall@K:** Did the model cite the correct section in the top K tokens?
2.  **Statutory Exact Match:** For definitions, does the output match the verbatim legal text?
3.  **Metamorphic Pass Rate:** Percentage of test cases where the model remained consistent despite noise.

---

# 4. Directory Structure & Artifacts

| Directory | File | Purpose |
| :--- | :--- | :--- |
| `data_pipeline/` | `statutes.jsonl` | Cleaned, segmented legal text (The "Silver" data). |
| `data_pipeline/` | `kg_edges.jsonl` | The adjacency list of the Legal Knowledge Graph. |
| `training/` | `adapter_config.json` | The LoRA configuration used for reproducibility. |
| `evaluation/` | `metamorphic_suite.jsonl` | Generated test cases for robustness testing. |