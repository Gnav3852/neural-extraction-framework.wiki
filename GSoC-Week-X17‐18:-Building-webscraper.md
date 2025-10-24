This week I built the webscraper component for NEF, which automatically collects recent, high-quality article snippets across ten topic categories to serve as “recent seeds” for evaluation. The scraper pulls data from curated RSS feeds, filters by recency, and extracts clean readable text using Readability and BeautifulSoup. Each article is normalized, deduplicated, and saved to a single CSV for downstream ingestion. The result is a lightweight, reproducible pipeline that continuously refreshes NEF’s text corpus with current, researchable snippets for relation extraction and predicate alignment.

## Overview

File Added: `GSoC25/NEF/webscrape.py`


## About the module

* Collect RSS feeds about 10 topics (e.g., Science & Technology, Politics, Music)
* Goes through each feed and skips broken ones
* Apply Readability to isolate the main article body; fall back to BeautifulSoup cleanup.
* Trim and normalize text

## Working with NEF

* Each snippet is fed to the NEF where it extracts up to 5 triples to form.
* NEF pipeline is fully used outputting triples.
* Works well but not perfect (Entities need to be better extracted)

<img width="929" height="535" alt="image" src="https://github.com/user-attachments/assets/0800d772-3266-4999-afc3-3834dcbbaffd" />

## Next Steps

* Use webscraper to find edge cases 
* Benchmark against Text2KGBench

