### Architecture Wiki

**Part I — High-Level**
* [1.1 System Context & Trust](#11-system-context--four-layer-trust-model)
* [1.2 Local GPU vs. AWS Cloud](#12-dual-deployment-topology-local-gpu-workstation-vs-aws-cloud)

**Part II — Deep Dives**
* [2.1 6-Stage Atomic Ingestion](#21-six-stage-atomic-ingestion-secret-gate--vector-cache)
* [2.2 cAST & Cross-Repo Graph](#22-lossless-cast-structural-splitting--cross-language-dependency-graph)
* [2.3 Schema, HNSW & RLS](#23-relational-data-model-partial-hnsw--row-level-security-enclave)
* [2.4 Hybrid RRF & Context Pack](#24-single-statement-hybrid-rrf-sql--context-pack-review-lifecycle)
* [2.5 Package & Module Matrix](#25-python-package--module-responsibility-matrix)

---

**Repository Links**
* [Main Repository](https://github.com/FerozeKuraishi/code-parser-rag-pipeline)
* [Visual Guide](https://github.com/FerozeKuraishi/code-parser-rag-pipeline/blob/main/docs/visual-guide.md)
* [Usage & Operations](https://github.com/FerozeKuraishi/code-parser-rag-pipeline/blob/main/docs/usage.md)
* [Measured Build Status](https://github.com/FerozeKuraishi/code-parser-rag-pipeline/blob/main/docs/build-status.md)
* [Design Specification](https://github.com/FerozeKuraishi/code-parser-rag-pipeline/blob/main/spec/Local%20build%20spec%20code%20knowledge%20base%20for%20AI-DLC.md)