## Intro

This summer, I worked on NEF (Neural Extraction Framework) under DBpedia for Google Summer of Code 2025. 

The goal was to design, build, and benchmark a large-scale framework for extracting RDF triples from natural text, integrating LLMs, embeddings, Redis grounding, and ontology alignment to enrich structured knowledge graphs.

## What Did I Do?

<img width="770" height="980" alt="NEF Workflow (1)" src="https://github.com/user-attachments/assets/d959fb05-5258-426c-a912-1a8534200e9e" />

### Neural Extraction Framework

The Neural Extraction Framework (NEF) is a hybrid system for extracting structured RDF triples from natural language text. It combines LLM-based semantic understanding with knowledge graph grounding, ensuring that every extracted entity and relation maps to a canonical concept in DBpedia.

* Text Input: A raw sentence (e.g., Albert Einstein was born in Ulm.”) enters the system.

* LLM Extraction: The model identifies textual entities (“Albert Einstein”, “Ulm”) and textual relations (“born in”).

* Entity Grounding (Redis lookup): Each entity is grounded to a DBpedia URI via a Redis search index, linking surface text to structured knowledge. If no subject/object is found, the triple is abandoned. Gets top-k for each candidate for disambiguation.

 → “Albert Einstein” → http://dbpedia.org/resource/Albert_Einstein; "Ulm" → http://dbpedia.org/resource/Ulm

* Relation Alignment (Embedding Search): Textual relations are embedded and matched against DBpedia ontology predicates using Gensim cosine similarity search. Before alignment, we precomputed an embedding index of all predicate URIs in the ontology using Gemini-001 embeddings, ensuring every comparison operates in a consistent semantic space. During runtime, the system retrieves the top-k closest predicates, measuring each of their similarities.

 → “was born in” → http://dbpedia.org/ontology/birthPlace

* Final Triple Construction (LLM Reasoning): A second reasoning pass by the LLM takes all top-k entity and predicate candidates (with their similarity scores) and constructs coherent RDF triples. If all candidate predicates fall below a confidence threshold (e.g., 0.5), the system switches to predicate-generation mode, prompting the LLM to infer a new relation based on full sentence context and assign it a new URI. Otherwise, it selects the highest-scoring grounded predicate and outputs a structured triple with existing DBpedia URIs — for example:

* * Albert Einstein → http://dbpedia.org/resource/Albert_Einstein
* * “was born in” → http://dbpedia.org/ontology/birthPlace
* * "Ulm" → http://dbpedia.org/resource/Ulm

### Additional Add-ons

Webscraper: Built an automated scraper that collects recent, high-quality article snippets across ten topic categories (e.g., ESPN, Pitchfork, Smithsonian Magazine, IGN, Atlas Obscura) using curated RSS feeds with Readability and BeautifulSoup. The cleaned and deduplicated text is saved to a unified CSV, which can then be fed into NEF to extract new triples and expand its knowledge graph.

Benchmark Integration/Custom Dataset: Developed a Text2KgBench-inspired evaluation pipeline and a custom benchmark spanning twelve domains to assess NEF’s triple extraction accuracy. Each entry includes multiple ground-truth triples, enabling detailed evaluation of macro-precision, macro-recall, and latency across diverse contexts.

## Quality Check / Next Steps

Overall, lets rate the pipeline and see how future DBpedia contributors can help.

These we the stats:
* Precision (0.36)
* Recall (0.60) 
* F1 (0.45)
* Latency (~96 s) 

Overall this can be improved. Some patterns I noticed included Subject-Object Inversion, Predicate Drift, Slight entity mismatch, and latency issues. Here are my possible solutions about the current pipeline and how we can extended a bit.


### Improvements

* Active-voice canon: Normalize all relations to agent→object direction.
* Entity canon: Lowercase, de-punctuate, and map to canonical KG labels.
* De-dup: Hash (subject, predicate, object) before scoring/saving.
* Speed: Batch + cache Redis/FAISS; reuse embeddings across examples.

### Extensions

* Type labeling: Attach schema-level metadata (e.g., nef:TripleType = {Biographical, Organizational, Geographical, Scientific}).
* Graph loading: Write NEF tripes to DBpedia-compatible RDF store
* Predicate Generation Staging: Find a way to get new predicates validated and inserted into the RDF


## What Code Was Merged? The GSoC25 folder.

* GSoC 24 implementation - Old NEF with local models; Used these files as the base for the new NEF and the old GSoC24 folders contain the modular test files (example: test file for Redis, Triple Extraction, Disambiguation)
* NEF Folder - This contains everything relevant to the final NEF implementation.
* Entity-linking-master - Different apporach of entity linking using SPARQL which we swapped for Redis + embeddings.
* Testfiles - More test files and first iterations of the pipeline
* Here is the pull request: https://github.com/dbpedia/neural-extraction-framework/pull/21

### Thank you all for an amazing summer of code!



