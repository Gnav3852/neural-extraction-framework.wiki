This week I added predicate generation to NEF so that we can choose a DBpedia ontology predicate that best matches a natural-language relation (e.g., “was born in”, “works at”). The approach uses DBpedia’s ontology as grounding/context and queries Gemini to propose candidate predicate URIs, then validates and scores them. There are a few issues but I have the parts to glue together.

## Overview

File Added: `GSoC25/predGen.py`

Purpose: Given a relation phrase (e.g., “was born in”), produce ranked DBpedia predicate URIs, validated against the ontology and enriched with metadata (label/comment/domain/range).

## Workflow 

### Step 1 — Ontology Load & Query
<img width="461" height="112" alt="image" src="https://github.com/user-attachments/assets/31224f2b-6b2f-4b97-a190-17ac94e70f69" />

* The query returns the complete set of predicates defined in the DBpedia Ontology (approximately 3,000). Due to the volume, we can cache the list or fetch only the predicates required for a given task.”

### Step 2 — Query Gemini

* Set the prompt input: Pass `relation_text` plus URIs pulled from the ontology. Keep comments concise.
* Instruction: Ask Gemini to choose 1–5 URIs from that shortlist. If none fits well, allow it to propose a new DBpedia-style URI (e.g., http://dbpedia.org/ontology/...).
* Output: Potential URIs for the triple

### Step 3 — Ontology Validation

<img width="362" height="65" alt="image" src="https://github.com/user-attachments/assets/50ef699e-f096-421e-8f3e-768d6c31c436" />

* Existence check (SPARQL ASK): Confirm each URI exists as a DBpedia `rdf:Property` and is in the `dbo:namespace`. Drop anything that fails.

## Results

<img width="785" height="86" alt="image" src="https://github.com/user-attachments/assets/b10dd29b-98d7-4f53-a6f2-20a23e21fbc2" />

(Had to hardcode the ontology context)

## Next steps

* Figure how to provide Gemini ontology context
* Score the newly generated predicates

