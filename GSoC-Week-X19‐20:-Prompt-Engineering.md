This week I focused on prompt engineering for NEF’s RDF triple extraction module. I refined the way NEF generates and normalizes triples by redesigning the LLM prompt that drives its structured extraction. The goal was to ensure stable JSON outputs, higher semantic precision, and improved coreference understanding; particularly around anaphora resolution (e.g., “he”, “she”, “it”) and discourse deixis (e.g., “this”, “that”, “here”, “there”).

## Overview

File Edited: `GSoC25/NEF/NEF.py

## About the prompts

Before:
The initial version extracted surface-level triples directly from text but had several issues:
* Ambiguous pronouns often led to incomplete or incorrect triples.
* Output occasionally contained malformed or extra text (non-JSON responses).
* Subjects and objects relied on surface forms rather than normalized entities.
<img width="470" height="170" alt="image" src="https://github.com/user-attachments/assets/7305f777-21d0-4b4f-a5b9-5d16830008e3" />


After:

Through several iterations, I introduced a system role, explicit normalization constraints, and reasoning directives for anaphora and discourse deixis.
This version yields structured, semantically consistent triples with minimal post-processing required.

<img width="698" height="284" alt="image" src="https://github.com/user-attachments/assets/bbcc54b7-1cb6-4731-9920-4434a7dbd235" />

## Effect

By incorporating anaphora resolution and discourse deixis, NEF now better links entities across sentences, capturing relationships that span beyond single-sentence contexts. This improves the accuracy and coherence of RDF extraction across entire passages, not just individual sentences.

## Next Steps

* Benchmark the NEF
