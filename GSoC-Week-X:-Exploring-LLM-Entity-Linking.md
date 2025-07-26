This week, I starting working with the initial version of the Entity-Linking module. It is a standalone LLM-based pipeline for intelligent entity linking. This system handles name normalization, context-aware disambiguation, and DBpedia URI lookup using only Python and API-based tools. It’s ideal for scalable deployments when Redis not available and offers high accuracy thanks to Gemini’s semantic reasoning.

## Overview
File Added: `RelationExtraction/Entitylinking/test_entity_linking_integration.py`

Module Added: `entity-linking-master`

Purpose: Given a raw text mention (e.g., "Barack Obama"), retrieve top DBpedia entity candidates using Redis surface forms and redirects. This version expands the concept into a new LLM-powered entity linking module offering intelligent, context-aware disambiguation using Gemini and DBpedia APIs.

## Entity-Linking Pipeline

### Step 1 – Canonical Name Normalization

Uses the Gemini LLM to convert raw mentions like "Apple" or "Barack Hussein Obama" into canonical surface forms like "Apple Inc." or "Barack Obama" that align with DBpedia conventions.

### Step 2 – Context Analysis

Analyzes the surrounding sentence or paragraph to extract:

* Entity type (person, company, place, etc.)
* Confidence score (LLM certainty on the match)
* Contextual keywords that support disambiguation

### Step 3 – DBpedia URI Lookup

Runs SPARQL queries to match the normalized name against DBpedia entities and return an actual URI like:
`http://dbpedia.org/resource/Apple_Inc`.

## Batch Processing

* Supports multiple entity mentions in one run
* Chunks them into batches for efficient Gemini + SPARQL querying
* Avoids latency from one-at-a-time processing

## Results

Mention | Context | Canonical Name | Type | Score | Keywords | Explanation | DBpedia URI
-- | -- | -- | -- | -- | -- | -- | --
Apple | I work at Apple as a software engineer | Apple_Inc. | company | 0.95 | technology, software, engineer, corporation | Refers to the technology company Apple, likely as an employer. | N/A.
Apple | I eat an apple every day for health | Apple | product | 0.95 | fruit, food, health, eat | Refers to the fruit, apple, as part of a healthy diet. | N/A
Paris | I visited Paris last summer for vacation | Paris | place | 0.99 | city, travel, vacation, Europe, France | Refers to the city of Paris, France, a popular tourist destination. | http://dbpedia.org/property/paris
Barack Obama | Barack Obama was the 44th president of the US | Barack_Obama | person | 0.99 | president, United States, politics, leader | Refers to Barack Obama, the 44th President of the United States. | N/A
Tesla | Tesla is a leading electric car company | Tesla,_Inc. | company | 0.95 | electric car, automotive, technology, innovation | Refers to the electric car company Tesla. | N/A

## Next Steps

* Compare against Redis
* Integrate with Redis 
* Use in Disambiguation Module
* Explore dynamic SPARQL queries

