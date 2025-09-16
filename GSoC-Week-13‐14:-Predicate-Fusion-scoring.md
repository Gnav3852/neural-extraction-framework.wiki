I’m adding a predicate fusion scoring stage to rank validated DBpedia predicate URIs for each extracted triple. The scorer blends a few simple signals (type checks + text similarity) into one score so we can pick the best predicate deterministically. It works well but certain things need to be polished and added.

## Overview

File added: `GSoC25/test_predicate_scoring.py`

Purpose: Given relation_text, (subject_uri, object_uri), and validated candidate predicate URIs, compute a fused score and return the top-ranked predicate (plus component scores for traceability).

## Workflow

### Inputs

* relation_text (e.g., “was born in”, “works at”) 
* subject_uri, object_uri (resolved entities)
* candidate_predicates (URIs that passed ontology validation)
* Predicate Metadata - Currently hardcoded

### Scoring

* Type Compatibility (binary 0/1) — subject matches domain, object matches range.
* Predicate Similarity (cosine TF-IDF) — relation_text vs predicate label/comment.
* Token Overlap (BM25-style) — word overlap between relation_text and predicate description.
* Description Similarity (cosine TF-IDF) — relation_text vs lightweight subject+object context.

### Fusion

### score = 0.4·type_compat + 0.3·pred_sim + 0.2·overlap + 0.1·desc_sim

## Results

<img width="389" height="353" alt="image" src="https://github.com/user-attachments/assets/f90ffb0a-e51e-4b91-91c9-d8c389f90eb0" />

## Next steps

* Load ontology metadata (label/comment/domain/range) for all dbo predicates or lazy-enrich unseen URIs at scoring time.
* Add better token overlap for true BM-25