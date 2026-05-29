# NL-Interpretation-Framework

This repository contains the evaluation artifacts associated with the **NL Interpretation Framework** for automated cloud service composition. The framework interprets natural language requests, identifies both explicit and implicit cloud service requirements, refines incomplete or business-oriented requests, and generates provider-independent service compositions expressed as **TOSCA templates**.

By combining request classification, Retrieval-Augmented Generation (RAG)-based reformulation, request completion, structured request representation, and deterministic TOSCA template generation, the framework significantly improves interpretation accuracy while reducing LLM hallucinations.

## Associated Publication

This repository accompanies the paper:

**A Hybrid LLM-Based Framework for Automated Cloud Service Composition from Natural Language**
*Wided Meflah, Hayet Brabra, Mohamed Sellami, Ali Nour Eldin, and Walid Gaaloul*

Accepted at the **IEEE International Conference on Services (SSE 2026)**.

## Repository Structure

```text
NL-Interpretation-Framework/
├── evaluation_data/
│   └── Benchmark dataset used to evaluate natural language request interpretation.
The dataset consists of template-based references and three types of requests, namely: Complete Service-Oriented, Incomplete Service-Oriented, and Business-Oriented requests.
│
└── evaluation_results/
    └── Experimental results obtained during the evaluation of the proposed framework and baseline LLMs using
 the following metrics: F1-score, embedding similarity, human evaluation, and ablation studies.
```



The evaluation artifacts provided in this repository support the reproducibility of the experimental results presented in the associated publication.
