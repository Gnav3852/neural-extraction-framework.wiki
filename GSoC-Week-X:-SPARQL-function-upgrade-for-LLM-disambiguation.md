This week, I focused on expanding NEF’s LLM disambiguation accuracy by upgrading collector.py with smarter context and validation utilities. The goal was to move beyond simple Wikipedia text usage and enable structured reasoning through focused sentence extraction, predicate validation, and type-based filtering.

## Summary

* File Modified: `RelationExtraction/collector.py`
* File Added: `RelationExtraction/test_collector_functions.py`
* Purpose: Provide contextual and semantic context to support LLM disambiguation with cleaner inputs and validation layers.

## Collector Enhancements - New Functions 

* `get_sentences_with_entities(article_text, subject, object_entity)` - Extracts only sentences containing both subject and object using NLTK.
* `get_predicates_between(subject_uri, object_uri)` - Returns all ontology-based predicates connecting two URIs (excludes wikiPageWikiLink).
* `get_entity_types(entity_uri)` - Returns a filtered list of DBpedia ontology classes for a given entity URI.

## Result:

* Focused context extraction to reduce noise in LLM inputs
* Predicate validation against real DBpedia triples
* Type-based filtering to enforce semantic compatibility
* Lightweight and testable helper functions
* Compatible with any subject-object entity pair

## Example Result:

<img width="962" height="554" alt="Screenshot 2025-07-19 171217" src="https://github.com/user-attachments/assets/1eeb7f14-2ad5-48be-8c84-e145fa636a2e" />



## Reflection:

These collector upgrades form the foundation of a more semantically aware disambiguation pipeline. Instead of feeding entire articles into the LLM, we now extract only what’s relevant which improves both accuracy and latency. Predicate and type validation provide an additional signal for the LLM to reason with structured knowledge. While the core disambiguation logic was already working, this new utility layer makes the pipeline more modular, scalable, and intelligent.

## Next Steps

* Integrate collector functions directly into the main disambiguation flow
* Add fallback logic for when no predicates exist between entities
* Continue testing against more entity pairs and edge cases