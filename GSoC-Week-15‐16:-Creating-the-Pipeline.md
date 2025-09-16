Pulled all the prototypes into a single end-to-end pipeline that takes raw text to linked triples. It wires Gemini (triple + predicate candidates), Redis/entity-linking-master (entity URIs), and fusion scoring to pick the best DBpedia predicate. It runs, but without full ontology context/closed-set shortlisting some predicates are off—next step is loading the ontology cache and tightening the scorer.

## Overview

File Created: GSoC25/pipeline2.py

Goal: Given input text, output resolved triples of the form (Subject_URI, Predicate_URI, Object_URI)


## Workflow 

* Extract clean JSON (subject, predicate, object) triples from the input text using Gemini.

* Resolve subjects and objects to DBpedia entity URIs via Redis surface-form lookup and entity-linking-master canonicalization, with a fallback to constructed URIs if needed.

* Ask Gemini to propose 1–5 DBpedia predicate URIs from the relation text (a closed-set shortlist is planned next).

* Rank the candidate predicates with fusion scoring—combining type compatibility and text-similarity signals—to select the best URI.

* Output the final resolved triple as (Subject_URI, Predicate_URI, Object_URI).

## Chart

<img src="https://github.com/user-attachments/assets/436aeaa1-baa2-4437-949a-c77c04def975" alt="NEF diagram" width="1000">

## Result

<img width="883" height="270" alt="image" src="https://github.com/user-attachments/assets/ac7efc06-d423-45b3-a53c-881addb1d332" />


## Next Steps

* Preload/cache all dbo predicates with label/comment/domain/range.
* Validate predicate URIs via SPARQL ASK and enrich metadata.
* Replace the hard-coded catalog with ontology-backed or lazy-enriched metadata.
* Canonicalize resource URIs (Attach the redis entity name at the end NOT the entity-linking-master one)
* Create a dataset for testing
