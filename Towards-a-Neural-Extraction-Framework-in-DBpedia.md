Project Summary

The goal of this project is to develop a Neural Extraction Framework for predicate resolution of wiki links among entities in Wikipedia articles.

This project aims to uncover implicit relationships between entities—those that are not currently captured by infoboxes or structured tables. By leveraging state-of-the-art neural models, this framework has the potential to generate millions of new RDF triples, significantly enriching DBpedia’s knowledge base. These triples can be released as part of a new dataset for public use, enabling deeper semantic understanding and more robust downstream applications.

The framework also introduces the use of semantic embeddings, LLMs, and vector search (e.g., FAISS) to perform accurate, scalable, and ontology-aware extraction of unstructured knowledge.



Current Pipeline Status (Baseline)
* Text Extraction: Pull raw text from Wikipedia pages via API/dumps.
* Entity & Relation Extraction: Transformer-based model (e.g., REBEL) extracts (subject, predicate, object) candidates.
* Entity Linking (modular):
* * DBpedia Lookup API
* * DBpedia Spotlight
* * Redis-based lookup
* * GENRE (HuggingFace) via script or pipeline
* Predicate Matching: Vector similarity (FAISS) matches extracted relations to DBpedia predicates.
* Triple Construction: Combine linked entities and matched predicates into RDF-style triples.
* Export: Outputs stored in CSV format; initial support for RDF export.

Goals for GSoC 2025

* Scale & Optimize - Make entity/relation extraction and linking fast and lightweight, capable of processing a lot of entities reliably.
* Predicate Generation - When no matching DBpedia predicate is found, enable the system to suggest new predicates—enhancing schema coverage.
* Ontology-Based Validation - Implement rigorous checks against ontology schema (e.g., type agreements, domain/range validity) to eliminate inconsistent triples.
* Relation Categorization - Add semantic labeling (e.g., causal, hierarchical, symmetric) to extracted relations, improving context-awareness.
* RDF Export Enhancements - Fully support clean export of validated triples in RDF/Turtle, facilitating downstream consumption and KG integration.

Architecture:
![NEF Architecture](https://github.com/user-attachments/assets/d5638af0-7d53-40fa-9c52-e9d150eeaa09)
