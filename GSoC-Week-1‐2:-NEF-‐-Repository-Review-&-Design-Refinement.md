This week was focused on getting deeply familiar with the existing Neural Extraction Framework (NEF) repository and aligning my proposed changes with the current codebase and refactor if needed. Major effort was spent on:

## Cloning and running the NEF repo locally
* Successfully ran the core extraction pipeline.
* Navigated through modules related to predicate generation, entity linking, and triple extraction.

## Reading through past work on predicate suggestion
* Studied the `entailment.ipynb` and related notebooks in `GSoC24/PredicateSuggestion/`.
* Understood the entailment-based predicate canonicalization approach using clustering and sentence similarity.

## Clarifying architectural expectations
* LLM-first extraction = a single API LLM emits raw entities + relations; rules/REBEL are mostly out.
* Hybrid retrieval pattern = Redis for entity candidates ＋ Graph for predicate embeddings (still debating on how).
* Loose coupling = every block (LLM, Redis, FAISS) is a stand-alone service with config-driven thresholds.
* Observability built-in = similarity scores for result monitoring.

## Challenges Faced
* Misalignment with older assumptions; corrected after a full code walkthrough.
* Design drift: Early pivot points needed restructuring after syncing with the team’s current goals

## Pivot Points Summary
* Switch from REBEL to LLMs: Drop REBEL and rule-based methods; instead, use API-based LLMs (e.g., OpenRouter, Gemini) 
* Predicate refinement via entailment: Use existing notebooks to implement threshold-based predicate selection and clustering before inserting into the database.
* Entity linking before storage: Store both raw and entity-linked triples; perform linking before database insertion for traceability and debugging.


## Next steps:
* Implement API-based LLM extraction (OpenRouter/Gemini) instead of local models
* Look into: Redis-based entity candidate store
* Refine predicate suggestion logic using entailment + thresholding from existing notebooks
* Improve entity linking and use linked context to enhance triple extraction and avoid duplicates

## New Architecture

<img width="770" height="980" alt="NEF Workflow (1)" src="https://github.com/user-attachments/assets/d959fb05-5258-426c-a912-1a8534200e9e" />
