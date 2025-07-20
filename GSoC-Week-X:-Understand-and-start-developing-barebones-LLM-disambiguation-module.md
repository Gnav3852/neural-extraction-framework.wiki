This week, I focused on expanding NEF’s triple disambiguation capabilities by developing a test pipeline that integrates Wikipedia context, predicate embedding search, and Gemini 1.5 Pro for LLM-based reasoning. This was designed to replace brittle local heuristics with a more scalable, flexible, and accurate disambiguation module. While entity linking is still mocked for now, the architecture is ready for Redis integration.

## LLM Disambiguation Test Pipeline

* File Added: `RelationExtraction/test_llm_disambiguation_input.py`
* Created context string for Gemini to use
* Purpose: Simulates a full disambiguation pass using:
* * Wikipedia-derived text
* * Predicate candidate search (ontosim_search)
* * Gemini API for final URI selection

## Features:

* Structured disambiguation flow for subject, predicate, and object
* Supports candidate predicate generation via vector similarity
* Uses focused sentence context extracted from Wikipedia
* Type-aware selection using DBpedia ontology constraints
* Modular and testable design

## Pipeline Inputs

* Original Text - Extracted with SPARQL
* Candidate Entity URIs - Mocked, from Redis in future
* Candidate Predicate URIs - From relation_similarity.py

## Output
* subject_URI - Selected DBpedia URI for subject
* predicate_URI - Selected DBpedia ontology property URI
* object_URI - Selected DBpedia URI for object

## Reflection

This initial neuro-symbolic disambiguation setup lays a strong foundation compared to earlier hard-coded or rule-based methods. By incorporating predicate embeddings, Wikipedia context, and LLM-based reasoning, we now have a working prototype that can intelligently select subject, predicate, and object URIs — a major step up from our previous approach.

While not yet fully integrated with real entity linking (Redis), this pipeline proves that LLM disambiguation works reliably when given structured inputs. Local models like REBEL struggled with hallucination and rigidity. In contrast, Gemini provides semantically grounded, structured outputs.

There’s more to be done, including full Redis integration, prompt tuning, and evaluation. But this represents a major milestone toward a robust, end-to-end triple extraction system.

## Next Steps

* Connect Redis to serve real entity candidates
* Merge disambiguation logic into main pipeline
* Add helper functions through SPARQL for better context string
* Add evaluation metrics (accuracy, coverage, etc.)
* Prompt tuning & error handling improvements

