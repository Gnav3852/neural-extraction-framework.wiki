This week, I focused on expanding NEF’s triple extraction capabilities by integrating Gemini 1.5 Pro as an API-based backend. The goal was to replace reliance on local models like REBEL and Llama with a scalable LLM API and compare performance across methods. This was due to the fact that these local models were not very powerful and were hallucinating

Gemini API Integration
* File Added/Modified: GSoC24/end-2-end-use.py
* New Function: extract_triples_with_gemini(text, api_key)
* Purpose: Uses Gemini 1.5 Pro to extract subject-predicate-object triples from raw text

Features:
* Structured JSON output
* Predicate mapping and light normalization
* Integrated entity linking using DBpedia

CLI Extension




Gemini Output

| subject       | predicate         | object                    | subject_URI                                              | predicate_URI                              | object_URI                                  |
|---------------|-------------------|----------------------------|-----------------------------------------------------------|---------------------------------------------|---------------------------------------------|
| Washington    | Is located in     | USA                        | https://dbpedia.org/resource/Washington,_D.C.            | http://dbpedia.org/ontology/locatedInArea  | https://dbpedia.org/resource/List_of_USA_Gymnastics_national_champions |
| Barack Obama  | Was president of  | United States of America  | https://dbpedia.org/resource/Barack_Obama                | http://dbpedia.org/ontology/president      | https://dbpedia.org/resource/United_States  |

Rebel Output

| subject   | predicate     | object         | subject_URI                                              | predicate_URI                              | object_URI                                  |
|-----------|---------------|----------------|-----------------------------------------------------------|---------------------------------------------|---------------------------------------------|
| Washington | Located in    | USA            | https://dbpedia.org/resource/Washington,_D.C.            | http://dbpedia.org/ontology/locatedInArea  | https://dbpedia.org/resource/List_of_USA_Gymnastics_national_champions |
| USA       | President of  | Barack Obama   | https://dbpedia.org/resource/List_of_USA_Gymnastics_national_champions | http://dbpedia.org/ontology/president      | https://dbpedia.org/resource/Barack_Obama   |