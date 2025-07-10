This week was focused on getting deeply familiar with the existing Neural Extraction Framework (NEF) repository and aligning my proposed changes with the current codebase. Major effort was spent on:

Cloning and running the NEF repo locally
* Successfully ran the core extraction pipeline.
* Navigated through modules related to predicate generation, entity linking, and triple extraction.

Reading through past work on predicate suggestion
* Studied the entailment.ipynb and related notebooks in GSoC24/PredicateSuggestion/.
* Understood the entailment-based predicate canonicalization approach using clustering and sentence similarity.

Clarifying architectural expectations
* Understood that the project should improve on, not reuse, prior projects like Text2KG, MindGraph, etc.
* Established that MindGraph’s design is a conceptual reference, but not to be integrated directly.
* Read through GraphRAG resources to better understand structured triple querying via knowledge graphs.

Challenges Faced
* Misalignment with older assumptions; corrected after a full code walkthrough.
* Understanding separation of goals: Clarified that we are not copying MindGraph but instead learning from its design principles.
* Design drift: Early pivot points needed restructuring after syncing with the team’s current goals

Pivot Points Summary
* Switch from REBEL to LLMs: Drop REBEL and rule-based methods; instead, use API-based LLMs (e.g., OpenRouter, Gemini) via LangChain for triple extraction.
* GraphRAG-style architecture: Combine a graph-based store (in-memory Dict for now) with FAISS for hybrid querying — structure + semantic.
* Predicate refinement via entailment: Use existing notebooks to implement threshold-based predicate selection and clustering before inserting into the graph.
* Entity linking before storage: Store both raw and entity-linked triples; perform linking before FAISS/graph insertion for traceability and debugging.

Next steps:
* Implement API-based LLM extraction using LangChain (OpenRouter/Gemini) instead of local models
* Build a GraphRAG-style hybrid retriever with FAISS + in-memory graph (Dict-based)
* Refine predicate suggestion logic using entailment + thresholding from existing notebooks
* Improve entity linking and use linked context to enhance triple extraction and avoid duplicates
