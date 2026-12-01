# Fahim Ahmed (`fahim-ling`) — Academic & Research Portal

> [!NOTE]
> **Live Portal:** [https://github.io](https://github.io)  
> **Researcher:** **Fahim Ahmed** (*Ahmed, Fahim* · Handle: [`fahim-ling`](https://github.com/fahim-ling) / *Fahim ling*)  
> **Profile:** Independent Computational Linguistics Researcher *(Linguistics Background, Kursk State University)*  
> **Research Initiative:** **SYLHEX Research** *(Low-Resource NLP & Computational Linguistics)*  
> **License:** `CC BY-NC 4.0` *(Documentation & Schemas)* · `MIT` *(Portal Source Code)*

Welcome to the central academic and research portal (`fahim-ling.github.io`) of **Fahim Ahmed (`fahim-ling`)**. This repository serves as the primary index for my ongoing independent research, open-science datasets, and relational data schemas in **Computational Linguistics (CL)**, **Low-Resource Natural Language Processing (NLP)**, and **Exploratory Psycholinguistics**.

---

## 📌 Research Scope & Active Projects

My work focuses on building structured, machine-readable linguistic resources for underrepresented languages—primarily **Sylheti (`syl`, Syloti Nagri `ꠍꠤꠟꠐꠤ ꠘꠣꠉꠞꠤ`)**—by bridging them with high-resource languages across distinct language families. All listed projects are **active, ongoing works-in-progress** undergoing iterative expansion and validation.

### 📂 Project Index

| Project & Repository Slug | Languages & Scripts | Current Stage & Technical Scope | Public Links |
| :--- | :--- | :--- | :--- |
| **5-Way Multilingual Parallel Corpus** (`Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP`) | `syl` (Syloti Nagri, Bangla script, Romanized), `bn`, `en`, `ru`, `de` | **Initial Release & Ongoing Expansion:** Sentence-level (`sXXXXX_vXX`) and lexicon-level (`lXXXXX_vXX`) parallel alignment across Indo-Aryan, Slavic, and Germanic families with controlled sociolinguistic metadata. | [GitHub](https://github.com/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) · [Hugging Face](https://huggingface.co/datasets/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) |
| **AuDHD Psycholinguistics in LRLs** (`audhd-psycholinguistics-lrl`) | `syl`, `bn`, `en`, `ru` | **Phase 1 — Schema Validation (`v1.4`) & `n=1` Exploratory Baseline:** Dual-table relational architecture (`cognitive_events.tsv` & `narrative_stylometry.tsv`) exploring multilingual code-switching, stylometry, and Sylheti tonogenesis under varying cognitive/physiological states using within-language CEFR baseline controls. | [Research Page](https://github.ioaudhd-psycholinguistics-lrl-showcase/) · [Showcase Repo](https://github.com) |

---

## 📐 Data Engineering & Methodological Standards

* **Pure Semantic Key (PSK) & Relational Indexing:** Uses hierarchical identifiers (`lXXXXX_vXX`, `sXXXXX_vXX`, `cXXXXX_eXX`, `nXXXXX_vXX`) to connect lexical concepts, parallel sentences, cognitive events, and stylometric samples cleanly without document drift.
* **Zero-Hallucination & Missing-Value Policy:** Unverified or missing linguistic forms and metadata cells are left strictly blank (`""` / `\t\t`) rather than filled with synthetic placeholders (`NaN`, `Null`, `N/A`) or fabricated entries.
* **Epistemic Transparency & Privacy Boundaries:** Single-subject (`n=1`) exploratory logs are explicitly scoped for hypothesis generation and schema validation—not clinical or population-level claims. Public repositories share methodological frameworks, schemas, and anonymized demo samples (`CC BY-NC 4.0`), while raw personal logs and working vaults remain strictly private.

---

## 🗂️ Portal Structure & Ecosystem Separation

* **`index.html`:** Search-engine and Schema.org (`JSON-LD`) optimized web frontend hosted at `https://github.io`.
* **`README.md`:** Human-readable academic index, methodological overview, and citation reference.
* **Privacy Architecture:** Public showcase and portal repositories remain strictly isolated from private Single Source of Truth (`SSOT`) datasets and automated backup vaults.

---

## 🚀 Ongoing Roadmap

* **Corpus Expansion:** Scaling the 5-way Sylheti parallel corpus with granular regional dialect (`Sylhet_Sadar`, `Sunamganj`, `Habiganj`, `Moulvibazar`, `Barak_Valley`, `Diaspora_UK`) and register annotations.
* **Schema & Baseline Refinement:** Iterative validation of the `v1.4` psycholinguistic schema and within-language CEFR baseline controls across multilingual production and comprehension tasks.
* **Academic Archiving:** Assigning permanent Digital Object Identifiers (DOIs) via Zenodo and integrating an ORCID iD for reproducible academic citation.

---

## 🤝 Collaboration & Contributing

* **Controlled Integrity:** To prevent data contamination and schema drift, repositories are maintained with strict access controls; unsolicited Pull Requests are not accepted without prior discussion.
* **Academic Inquiries:** Researchers interested in low-resource NLP, Syloti Nagri digitization, or psycholinguistic methodology are welcome to connect via LinkedIn or GitHub.

---

## 🔗 Profiles & Verification

* **Academic Portal:** [https://github.io](https://github.io)
* **GitHub (`fahim-ling`):** [https://github.com/fahim-ling](https://github.com/fahim-ling)
* **Hugging Face (`fahim-ling`):** [https://huggingface.co/fahim-ling](https://huggingface.co/fahim-ling)
* **LinkedIn:** [Fahim Ahmed](https://linkedin.com)

---

## 📜 License & Attribution

* **Portal Documentation, Schemas & Methodological Summaries:** Licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org)**. Non-commercial academic sharing and adaptation are permitted with explicit attribution to **Fahim Ahmed (`fahim-ling`)**.
* **Portal HTML/CSS Template Code:** Licensed under the **MIT License**.
* **Commercial Restriction:** Unauthorized commercial redistribution, automated scraping, or proprietary commercial AI model training without prior written permission is prohibited.
* **Private Research Vaults & Raw Logs:** **All Rights Reserved**.

---

## 📋 Citation

If you reference this academic portal, methodological framework, or data architecture in your work, please cite it as follows:

**APA Format:**
> Ahmed, F. (2026). *Fahim Ahmed (fahim-ling) — Academic & Research Portal*. GitHub Pages. https://github.io

**BibTeX Format:**
```bibtex
@misc{ahmed2026portal,
  author       = {Ahmed, Fahim},
  title        = {Fahim Ahmed (fahim-ling) — Academic & Research Portal},
  year         = {2026},
  publisher    = {GitHub Pages},
  howpublished \(= {\url{https://github.io}} \)}
```
