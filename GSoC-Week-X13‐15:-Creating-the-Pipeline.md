Pulled all the prototypes into a unified end-to-end NEF pipeline that now takes raw text to fully linked triples. The system connects every major stage — using Redis to fetch entity candidates, Gemini for triple extraction and predicate embedding, and the ontology index to retrieve and validate DBpedia predicates. At runtime, a text input flows through extraction, entity resolution, predicate alignment, and SPARQL validation, producing clean, grounded triples ready for insertion into the knowledge graph.

## Overview

FIle Created: GSoC25/NEF/NEF.py

Goal: Given input text, output resolved triples of the form (Subject_URI, Predicate_URI, Object_URI)


## Workflow 

* Extract triples: Use Gemini to generate clean JSON (subject, predicate_text, object) triples from raw text.

* Resolve entities: Lookup subjects and objects in Redis to map surface forms to DBpedia entity URIs.

* Retrieve predicates: Embed the relation text and query the precomputed DBpedia predicate embeddings to get top-K candidate URIs.

* Disambiguate: Pass the top candidate predicates, relation text, and entity context to Gemini to choose the most semantically correct DBpedia predicate URI.

* Output: Emit the final resolved triple (Subject_URI, Predicate_URI, Object_URI).

## Chart

<img width="770" height="980" alt="NEF Workflow (1)" src="https://github.com/user-attachments/assets/d959fb05-5258-426c-a912-1a8534200e9e" />

## Result

<img width="715" height="178" alt="image" src="https://github.com/user-attachments/assets/e6a5b8fd-8caa-4bf9-a585-04abe9549b45" />


## Next Steps

* Finetune pipeline for better triple extraction
* Create webscraper to get local news to expand knowledge base
* Benchmark the pipeline
