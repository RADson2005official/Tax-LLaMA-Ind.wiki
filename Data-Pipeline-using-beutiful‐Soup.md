Welcome to the Tax-LLaMA-Ind wiki!

Here is a technical breakdown of your **Tax-LLaMA-Ind** project for research documentation. This covers the System Architecture, Knowledge Graph Schema, and Methodology based on your file structure.

### 1. System Architecture Diagram

This diagram illustrates the flow from raw data acquisition to model fine-tuning.

```mermaid
graph TD
    subgraph "Data Acquisition Phase"
        Web[Indian Kanoon / Web Source] -->|fetch_act.py| Raw[raw_act.jsonl]
        Raw -->|HTML Cleaning| Raw
    end

    subgraph "Data Processing Phase"
        Raw -->|parser.py| Struct[statutes.jsonl]
        Struct -->|Text Normalization| CleanText[Cleaned Legal Text]
    end

    subgraph "Knowledge Engineering Phase"
        CleanText -->|kg_builder.py| KG_Engine[KG Construction Engine]
        KG_Engine --> Nodes[kg_nodes.jsonl]
        KG_Engine --> Edges[kg_edges.jsonl]
        
        Nodes & Edges -->|Graph Traversal| Context[Contextual Context]
    end

    subgraph "Model Training Phase"
        CleanText & Context -->|Data Formatting| Instruct[instruction_tuning.jsonl]
        Instruct -->|LoRA / QLoRA| BaseLLM[Base LLaMA Model]
        BaseLLM -->|Fine-Tuning| TaxLLM[Tax-LLaMA-Ind Model]
    end

    style Web fill:#f9f,stroke:#333,stroke-width:2px
    style TaxLLM fill:#bbf,stroke:#333,stroke-width:2px
```

---

### 2. Knowledge Tree & Ontology (KG Schema)

For a legal domain (Income Tax Act), the Knowledge Graph is structured hierarchically with cross-reference edges.

#### **Hierarchical Structure (The Tree)**
*   **Root:** Income Tax Act, 1961
    *   **Chapter:** (e.g., Chapter IV - Computation of Total Income)
        *   **Part:** (e.g., Part D - Profits and Gains of Business or Profession)
            *   **Section:** (e.g., Section 44AD)
                *   **Sub-section:** (e.g., 44AD(1))
                *   **Clause:** (e.g., Clause (ii))
                *   **Explanation:** (Clarifications appended to sections)

#### **Graph Schema (Nodes & Edges)**
Based on `kg_builder.py`, your graph likely follows this schema:

| Element | Type | Description |
| :--- | :--- | :--- |
| **Node** | `SECTION` | The primary legal unit (e.g., "Section 10"). |
| **Node** | `TERM` | Defined legal terms (e.g., "Assessment Year", "Person"). |
| **Node** | `CHAPTER` | Grouping of sections. |
| **Edge** | `REFERENCES` | When Section A mentions Section B (e.g., "Subject to provisions of Sec 40..."). |
| **Edge** | `DEFINES` | When a Section defines a Term. |
| **Edge** | `BELONGS_TO` | Hierarchical link (Section -> Chapter). |

**Visual Representation of a Graph Fragment:**
```mermaid
graph LR
    S10((Section 10)) -- BELONGS_TO --> Ch3[Chapter III]
    S10 -- DEFINES --> T_Income[Term: Total Income]
    S10 -- REFERENCES --> S14((Section 14))
    S80C((Section 80C)) -- AMENDS --> S10
```

---

### 3. Technical Research Details

#### **A. Data Pipeline Methodology**
1.  **Ingestion (`fetch_act.py`):**
    *   **Strategy:** Heuristic crawling targeting `/doc/` endpoints.
    *   **Constraint:** Rate-limiting (sleep timers) to respect `robots.txt` and server load.
    *   **Output:** Unstructured HTML blobs stored in JSONL for line-by-line processing.

2.  **Parsing & Structuring (`parser.py`):**
    *   **Objective:** Convert unstructured HTML into a structured Legal Document Object Model (LDOM).
    *   **Technique:** Regex pattern matching for Section headers (e.g., `^Section \d+[A-Z]*`).
    *   **Noise Reduction:** Removal of navigation bars, footers, and non-statutory text.

3.  **Knowledge Graph Construction (`kg_builder.py`):**
    *   **Entity Extraction:** Identifying "Section X" and "Article Y" within the text body.
    *   **Relation Extraction:** Linking sections based on citation patterns. This is crucial for legal reasoning because a single section rarely stands alone; its validity often depends on other sections.

4.  **Instruction Tuning Dataset (`instruction_tuning.jsonl`):**
    *   **Format:** Likely Alpaca or ShareGPT format.
    *   **Prompt Engineering:**
        *   *Input:* "What are the deductions available under Section 80C?"
        *   *Context:* (Retrieved from `statutes.jsonl` + `kg_edges.jsonl`)
        *   *Output:* (The legal text + simplified explanation).

#### **B. Model Training Strategy (Planned)**
*   **Base Model:** LLaMA (7B or 13B parameters).
*   **Technique:** **PEFT (Parameter-Efficient Fine-Tuning)** using **LoRA**.
    *   *Why:* Full fine-tuning is computationally expensive. LoRA freezes pre-trained weights and injects trainable rank decomposition matrices.
*   **Objective:** Causal Language Modeling (CLM) with a focus on minimizing hallucination in legal citations.

### 4. Key Metrics for Evaluation
When you reach the `evaluation/` phase, you should document these metrics:
1.  **Citation Accuracy:** Does the model cite the correct Section number? (Crucial for Law).
2.  **Hallucination Rate:** How often does it invent non-existent laws?
3.  **ROUGE/BLEU Scores:** Comparison against expert-written legal summaries.
