the evaluation framework and system architecture.

### 1. System Architecture Diagram

This diagram illustrates the end-to-end flow from raw data ingestion to the final Knowledge Graph construction.

```mermaid
graph TD
    subgraph "Data Ingestion Layer"
        Web[Indian Kanoon Source] -->|fetch_act.py| RawJSON[raw_act.jsonl]
        RawJSON -->|HTML Cleaning| RawText[Raw Text Data]
    end

    subgraph "Preprocessing Layer (parser.py)"
        RawText -->|Regex Filtering| CleanText[Cleaned Legal Text]
        CleanText -->|Segmentation| Segments[Structured Segments]
        Segments -->|Heuristic Rules| LDOM[Legal Document Object Model]
        
        note1[Detects: Provisos, Explanations, Main Clauses]
        Segments -.-> note1
    end

    subgraph "Knowledge Engineering Layer (kg_builder.py)"
        LDOM -->|Entity Extraction| Nodes[kg_nodes.jsonl]
        LDOM -->|Relation Extraction| Edges[kg_edges.jsonl]
        
        Nodes -->|Schema: Statute, Concept| KG[Knowledge Graph]
        Edges -->|Schema: CITES, DEFINES| KG
    end

    subgraph "Evaluation Layer"
        KG -->|Ground Truth| GoldSet[Silver/Gold Standard Set]
        GoldSet -->|Metrics| Eval[Performance Report]
    end

    style Web fill:#f9f,stroke:#333,stroke-width:2px
    style KG fill:#bbf,stroke:#333,stroke-width:2px
```

---

### 2. Evaluation Framework

Since this is a domain-specific legal LLM project, standard NLP metrics (like BLEU) are insufficient. The evaluation must focus on **legal accuracy** and **structural integrity**.

#### **A. Evaluation Metrics**

| Metric Category | Metric Name | Description | Formula / Method |
| :--- | :--- | :--- | :--- |
| **Retrieval** | **Citation Recall@K** | Percentage of correct legal sections retrieved in top K results. | $\frac{|Relevant \cap Retrieved|}{|Relevant|}$ |
| **Generation** | **Hallucination Rate** | Frequency of generating non-existent sections or case laws. | Manual Review / Regex Check against Statute DB |
| **Structure** | **Segmentation Accuracy** | Accuracy of correctly identifying Provisos vs. Explanations vs. Main Clauses. | $\frac{Correctly \ Classified \ Segments}{Total \ Segments}$ |
| **KG Quality** | **Link Prediction** | Ability to predict missing citations between sections (e.g., Sec 10 -> Sec 14). | Hits@10, MRR (Mean Reciprocal Rank) |

#### **B. Evaluation Datasets (Proposed)**

1.  **Silver Set (`silver_set.jsonl`):**
    *   *Source:* Automatically generated from the `statutes.jsonl` using high-confidence regex patterns.
    *   *Use Case:* Large-scale automated testing of the retrieval system.
2.  **Metamorphic Test Suite (`metamorphic_suite.jsonl`):**
    *   *Concept:* Apply transformations to input queries that shouldn't change the legal outcome.
    *   *Example:*
        *   *Original:* "What is the tax on winning lotteries?"
        *   *Transformed:* "Tax liability for lottery winnings under the Act."
        *   *Expectation:* Both must retrieve **Section 115BB**.

---

### 3. Technical Implementation Details

#### **A. Parsing Logic (parser.py)**
The parser implements a **Finite State Heuristic** approach rather than a pure ML approach. This ensures determinism in legal text processing.

*   **State Machine States:** `MAIN`, `PROVISO`, `EXPLANATION`.
*   **Transition Triggers:**
    *   `MAIN` -> `PROVISO`: Line starts with "Provided that..."
    *   `ANY` -> `EXPLANATION`: Line starts with "Explanation..."
*   **Noise Filtering:** Uses a blacklist of regex patterns (e.g., `r"Share Link.*"`, `r"Mobile View.*"`) to remove web-scraper artifacts.

#### **B. Knowledge Graph Schema (kg_builder.py)**

The Knowledge Graph is designed to capture the inter-dependencies of the Act.

*   **Nodes:**
    *   `Statute`: Represents a specific Section (e.g., "Section 10").
    *   `Concept`: Represents a defined term (e.g., "Assessment Year").
*   **Edges:**
    *   `CITES`: Explicit reference (e.g., Section 10 *cites* Section 14).
    *   `DEFINES`: Definition extraction (e.g., Section 2 *defines* "Person").
    *   `AMENDS`: (Future Scope) Temporal tracking of amendments.

#### **C. Data Pipeline Flow**
1.  **Raw Ingestion:** fetch_act.py handles rate limiting (`time.sleep(1)`) and user-agent rotation to ensure ethical scraping.
2.  **Normalization:** parser.py converts HTML entities and non-standard whitespace into canonical text.
3.  **Graph Construction:** kg_builder.py iterates through normalized text to build the adjacency list for the graph.

### 4. Directory Structure for Evaluation

To support this evaluation framework, ensure your `evaluation/` folder is populated as follows:

```text
evaluation/
├── baseline.py              # Zero-shot performance of base LLaMA
├── rag_baseline.py          # Performance with basic RAG (noevaluation/
├── baseline.py              # Zero-shot performance of base LLaMA
├── rag_baseline.py          # Performance with basic RAG (no fine-tuning)
├── metamorphic_relations.py # Script to generate transformed queries
├── silver_set.jsonl         # Automated ground truth
└── results/                 # Folder for storing metric logs
