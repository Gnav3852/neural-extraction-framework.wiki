For the final weeks, I focused on evaluating NEF’s triple-extraction accuracy using a controlled benchmark Text2KgBench. The goal was to quantify how well NEF’s structured extraction aligns with curated ground truth data and to identify bottlenecks in normalization and runtime performance. I quickly began to realized that its formatting deemed uncooperative so I had to improvise.

## Overview


File Added: GSoC25/NEF/Bench.py

Folders Added: GSoC25/NEF/ground_truth and GSoC25/NEF/test
* Contains the Text2kgBench dataset and my NEF dataset.

## Text2KgBench

Text2KgBench is a benchmark framework created for evaluating structured triple extraction systems by providing sentence-level inputs paired with ground-truth knowledge-graph triples across diverse domains. This is ideal for the NEF. So I started by important the test and ground truth files into the Repo. Then I created a script to take the test file and pass it through the NEF then compare it against the ground truth. It ended up being pretty messy as seen here:

`GT: {'sub': 'Guild Wars 2 : Heart of Thorns', 'rel': 'developer', 'obj': 'ArenaNet'}`

`NEF: {'subject': 'guild wars 2: heart of thorns', 'rel': 'developer', 'object': 'arena net'}`

Text2KgBench provided a good starting point, but its formatting and entity representations differed significantly from NEF’s output. Entities were often written in inconsistent casing or tokenization styles. These mismatches (capitalization, spacing, surface forms) made fair evaluation difficult unless both systems referenced the same knowledge graph or normalization pipeline.

## NEF-bench

To obtain more interpretable scores, I created a custom benchmark with multi-triple examples spanning diverse topics: technology, history, science, and entertainment. The ground truth was in the NEF's normalized format.

Example Sentence:
Martin Luther King Jr., a Baptist minister and civil rights leader, served as the first president of the Southern Christian Leadership Conference during the 1950s.

Ground Truth: 

`[{'subject': 'martin luther king jr', 'predicate': 'president', 'object': 'southern christian leadership conference'},`
 `{'subject': 'martin luther king jr', 'predicate': 'is part of', 'object': 'southern christian leadership conference'}]`

NEF Response:

`[{'subject': 'martin luther king jr', 'predicate': 'ist', 'object': 'civil rights leader'},`
 `{'subject': 'martin luther king jr', 'predicate': 'is part of', 'object': 'southern christian leadership conference'},`
 `{'subject': 'southern christian leadership conference', 'predicate': 'first leader', 'object': 'martin luther king jr'},`
 `{'subject': 'martin luther king jr', 'predicate': 'president', 'object': 'southern christian leadership conference'}]`

Analysis:

This case demonstrates balanced precision and recall, NEF successfully captured both correct relationships (“president” and “is part of”) while introducing a few redundant or semantically similar triples (“ist”, “first leader”). It highlights how the model often retrieves extra relational noise rather than missing facts — a sign that predicate-level filtering and canonicalization could significantly improve precision without hurting recall.

## Overall Stats

<img width="525" height="258" alt="image" src="https://github.com/user-attachments/assets/657e5b1f-1e71-4607-b9d8-b87617217a3f" />

* Precision (0.36) — Roughly one-third of all extracted triples exactly matched a ground-truth triple. Most precision losses stemmed from overgeneration: NEF produced multiple semantically valid but lexically mismatched predicates (e.g., “founder” vs. “founded by”, “developer” vs. “creator”).

* Recall (0.60) — NEF successfully recovered about 60 % of the facts present in ground truth. This indicates that the model is retrieving the right ideas but often using slightly different phrasing or entity forms that fail strict equality checks.

* F1 (0.45) — The harmonic mean reflects a good balance between recall and precision, suggesting that NEF understands most relationships but needs better normalization and filtering.

* Latency (~96 s) — Each example took roughly 1½ minutes to process end-to-end. This is dominated by Redis grounding and embedding lookup overhead, not LLM reasoning time. Caching or batch embedding retrieval would likely reduce this by an order of magnitude.

## Takeaways 

* Subject–Object Inversion: Some triples are flipped (“Elon Musk — founder — SpaceX” vs. “SpaceX — founded by — Elon Musk”).
* Predicate Drift: Similar meanings use different wording (“located in” vs. “is part of”).
* Entity Mismatch: Same entity written differently (“grand theft auto” vs. “grand theft auto (series)") causes false negatives.
* Duplicate Triples: NEF repeats high-confidence facts several times, lowering precision.
* Latency: Repeated grounding and embedding lookups create long runtimes (~90 s per sentence).
* Ontology Noise: Some odd predicates (“ist”, “leader party”) come from inconsistent ontology terms.

## Possible solutions

* Subject–Object Inversion: A potential fix is to standardize all relations to active-voice predicates, ensuring triples consistently follow an agent-to-object direction
* Predicate Drift: Use similarity scoring or synonym dictionaries to align equivalent relations (“located in” ↔ “is part of”).
* Entity Mismatch: Normalize surface forms with lowercasing, punctuation removal, and KG-based canonical names.
* Duplicate Triples: Deduplicate by hashing (subject, predicate, object) before scoring or saving outputs.
* Latency: Batch Redis and FAISS lookups, and cache embeddings between runs to avoid repeated grounding.
* Ontology Noise: Filter predicate candidates to a controlled vocabulary (e.g., DBpedia or custom NEF ontology).
