This week, I worked on integrating Redis into NEF’s entity linking flow by implementing a statistical candidate resolution module. This system relies on computed frequency data from Wikipedia, enabling fast and deterministic entity linking. The Redis-based module uses surface form frequency tables and redirect chains to select the most probable DBpedia entity.

## Overview

* File Added: `RelationExtraction/Entitylinking/test_redis.py`
* Purpose: Given a raw text mention (e.g., "Barack Obama"), retrieve top DBpedia entity candidates using Redis surface forms and redirects.

## Setting up Redis

* Setting up redis was quite a challenge has we had to load `surface-forms.rdb` (1.5 GB) into an afforable redis store.
* After finding one we loaded: 
* * DBpedia surface forms hash table 
* * DBpedia redirects hash table

## Process Overview

### Step 1 — Surface Form Lookup

* Takes the raw entity mention and queries the Redis surface forms database. Returns all DBpedia entity candidates linked to that phrase, along with their support counts.

* Example:
`"Barack Obama" →`
 `{"Barack_Hussein_Obama": 3, "Barack_Obama": 6, "Barack_Obama_Sr.": 1}`

### Step 2 — Redirect Resolution

* Uses Redis to recursively resolve aliases to their canonical DBpedia entities.

* Example:
`"Barack_Hussein_Obama" → "Barack_Obama"`

### Step 3 — Support Aggregation

* Merges support counts for all surface forms that map to the same final entity.

* Example:
"Barack_Obama" gets a total support of 9.0 from multiple redirect-resolved variants.

### Step 4 — Score Normalization

* Normalizes support counts so the most supported entity gets a score of 1.0, and all others are scaled proportionally.

### Step 5 — Threshold Filtering & Ranking

* Filters out candidates below a minimum threshold (default 0.01), sorts the rest by score, and returns top-k entities.

## Results

<img width="535" height="448" alt="image" src="https://github.com/user-attachments/assets/b5054b9e-73c8-453f-ab55-0c51fbd5f938" />

## Next Steps

* Explore LLM Entity linking
* Integrate this into disambiguation pipeline
* Look into SPARQL more

