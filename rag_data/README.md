# RAG Resume Bullet Knowledge Base (`rag_data/`)

This directory powers the **Retrieval-Augmented Generation (RAG)** pipeline in Milestone 5 for rewriting weak resume bullet points.

## How It Works
1. When a weak bullet is detected in a resume (e.g. *"Helped with quality evaluation"*), the system embeds it with `all-MiniLM-L6-v2`.
2. It retrieves the **top-3 most semantically similar strong bullet examples** from the files in this directory.
3. These examples are injected directly into the LLM prompt as few-shot style guides, ensuring rewritten bullets follow the Google "XYZ" formula:
   > *"Accomplished [X] as measured by [Y], by doing [Z]"*

---

## Supported File Formats

### 1. JSON Files (`*.json`)
You can add categorized JSON files (e.g. `my_domain_bullets.json`):
```json
[
  {
    "bullet": "Architected distributed caching with Redis Cluster, slashing 95th-percentile latency from 450ms to 28ms across 10M daily requests.",
    "domain": "Backend Systems",
    "skills": ["redis", "distributed systems", "python"]
  },
  {
    "bullet": "Trained transformer model achieving 93.8% F1 on NER extraction across 100K clinical records.",
    "domain": "Machine Learning",
    "skills": ["transformers", "nlp", "pytorch"]
  }
]
```
*(Or simply a JSON array of strings: `["Bullet 1...", "Bullet 2..."]`)*

### 2. Plain Text Files (`*.txt`)
You can drop plain `.txt` files containing strong bullets (one bullet per line):
```text
• Engineered real-time WebSocket service in Go supporting 50,000 concurrent connections.
• Reduced infrastructure costs by 35% through containerization and AWS Spot Fleets.
```

The system automatically loads, parses, indexes, and embeds all `.json` and `.txt` files in this folder upon startup.
