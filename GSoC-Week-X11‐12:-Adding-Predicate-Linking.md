This week I added predicate generation to NEF, allowing the system to align natural-language relations (e.g., “was born in”, “works at”) with the most appropriate DBpedia ontology predicates. The module uses Gemini embeddings to score and select candidate predicates from the ontology itself, ensuring that suggestions stay grounded in DBpedia’s schema. Each candidate URI is then validated through SPARQL checks before ranking. There are still a few edge cases to resolve, but all the main components are now connected and functioning together.

## Overview

File Added: `GSoC25/predGen.py`

FIle Added: `GSoC25/NEF/Embeddings.py`

## Workflow 

### Step 1 — Ontology Load & Query
<img width="461" height="112" alt="image" src="https://github.com/user-attachments/assets/31224f2b-6b2f-4b97-a190-17ac94e70f69" />

* The query returns the complete set of predicates defined in the DBpedia Ontology (approximately 3,000). Due to the volume, we will generate embeddings with the embedding-001 api provided by gemini.”

### Step 2 — Create Embeddings

* For each dbo: predicate, build an embedding text (localname + rdfs:label + rdfs:comment) to keep candidates grounded in the ontology.
* Batch-embed with Gemini embedding-001, forcing a fixed output dimension (outputDimensionality=768) on every request.
* *  This resolves prior dimension drift across batches/caches that caused shape errors during cosine similarity and ANN prep.
* *  Each batch is validated (count matches input; vectors are float32); any old caches with different dims are invalidated and re-embedded.
* Persist artifacts for reuse:
* * predicates.csv (URIs)
* * predicate_labels.csv (exact text embedded)
* * embeddings.npy (uniform shape: N × 768)
<img width="418" height="244" alt="image" src="https://github.com/user-attachments/assets/4bef79b3-d00c-423c-b110-bb8d4f57133c" />

### Step 3 — Embedding Query & Retrieval
* Embed the relation phrase: Use the same Gemini model and outputDimensionality (768), then L2-normalize the query vector.
* Score using Cosine Similarity and take top 10


<img width="501" height="172" alt="image" src="https://github.com/user-attachments/assets/8dbfa77b-d640-411f-83c5-d6fc2a9db9ba" />


## Next steps

* Plug into disambiguation pipeline

