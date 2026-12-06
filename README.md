## Nick Ashouri

**AI Engineer · LLM document pipelines for German healthcare** · Arnsberg, Germany

Building AI pipelines that handle real documents, not demos.

<img src="thesis-pipeline.svg" alt="Animated diagram of the thesis pipeline: scanned report, OCR agent, extraction agent, Pydantic validation, structured data" width="100%">

---

### At work (Reha Assist GmbH)

- **Document AI in production:** Azure Function App (Azure OpenAI GPT-6.1, LangChain) that classifies, indexes and summarises ~220 medical documents a day for a healthcare DMS at ~80% accuracy, cutting handling time from ~30 minutes to seconds per document.
- **Model routing:** GPT-6.1 Terra for OCR and simple steps, GPT-6.1 Sol for reasoning, to balance accuracy against API cost.
- **Privacy filter:** building an open-source LLM step that redacts patient data before anything reaches the cloud.
- **BI:** 20+ Power BI dashboards on Navision ERP, Enaio DMS and Microsoft HR data across 8 departments.

### Projects

- **MSc thesis:** two-stage LangGraph pipeline that extracts clinical findings from orthopaedic expert reports. 252 real reports at €0.09 each, 0 errors in 257 physician-checked values. FastAPI, 158 tests, strict mypy.
- **[More than a Hack 2027](https://github.com/nick9248/more_than_a_hack_2027):** ball-possession labelling from tracking data of a full professional match (199k frames). Team lead; rank 207 of ~760, spellF1 0.533 vs baseline 0.243.

### Research

5 publications in rehabilitation and clinical data science: 1 published, 4 under peer review.

**Published**
- "Long-term care of polytraumatized patients, requirements for rehabilitation management", *Die Unfallchirurgie*, Oct 2025

**Under peer review**
- "Effectiveness of Telephone-Based Health Visits in Musculoskeletal Rehabilitation", *Das Gesundheitswesen* *(corresponding author)*
- "Detecting disorders early in the healing process: Telephone support during the healing process using the ICUC score", *BMC Health Services Research*
- "Langzeitbetreuung polytraumatisierter Patienten – Teil 2", *Die Unfallchirurgie*
- "Pflegeberatung – Stärken und Schwächen", *Zeitschrift für Gerontologie und Geriatrie*

---

**Stack**

`Python` · `Azure OpenAI` · `LangChain` · `LangGraph` · `FastAPI` · `Pydantic` · `scikit-learn` · `SQL` · `Power BI`

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nick_Ashouri-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nick-ashouri-768041177)
[![Website](https://img.shields.io/badge/ashouri.me-Website-0A66C2?style=flat)](https://www.ashouri.me)
