# Fahim Ahmed (`fahim-ling`) — Research & Portfolio Portal

> [!NOTE]
> **Live Portal:** [https://fahim-ling.github.io/](https://fahim-ling.github.io/)  
> **Researcher:** **Fahim Ahmed** (*Ahmed, Fahim* · Handle: [`fahim-ling`](https://github.com/fahim-ling) / *Fahim ling*)  
> **Academic Status:** Undergraduate Linguistics Student *(Kursk State University)* · Independent Computational Linguistics Researcher  
> **Research Initiative:** **SYLHEX Research** *(Low-Resource NLP & Computational Linguistics)*  
> **License:** [`CC BY-NC 4.0`](https://creativecommons.org/licenses/by-nc/4.0/) *(Documentation, Schemas & Datasets)* · `MIT` *(Portal Source Code)*

Welcome to the independent research and portfolio portal (`fahim-ling.github.io`) of **Fahim Ahmed (`fahim-ling`)**. This repository serves as the central index for my ongoing work in **Computational Linguistics (CL)**, **Low-Resource Natural Language Processing (NLP)**, **Exploratory Psycholinguistics**, and **Applied AI Engineering**.

## 📌 Research Scope & Active Projects

My research focuses on building structured, machine-readable linguistic resources for underrepresented languages—primarily **Sylheti (`syl`, Syloti Nagri `ꠍꠤꠟꠐꠤ ꠘꠣꠉꠞꠤ`)**—by bridging them with high-resource languages across distinct language families. All listed projects are **active, ongoing works-in-progress** undergoing iterative expansion and validation.

### 📂 Research & Dataset Index

| Project & Identifier | Languages & Scripts | Current Stage & Technical Scope | Public Links |
| :--- | :--- | :--- | :--- |
| **5-Way Multilingual Parallel Corpus** (`Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP`) | `syl` (Syloti Nagri, Bangla script, Romanized), `bn`, `en`, `ru`, `de` | **Initial Release & Ongoing Expansion:** Sentence-level (`sXXXXX_vXX`) and lexicon-level (`lXXXXX_vXX`) parallel alignment across Indo-Aryan, Slavic, and Germanic families with controlled sociolinguistic metadata. | [Hugging Face (Full Dataset)](https://huggingface.co/datasets/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) · [GitHub (Samples & Schema)](https://github.com/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) |
| **Neurodivergent & Cognitive-State Psycholinguistics in LRLs** (`audhd-psycholinguistics-lrl-showcase`) | `syl`, `bn`, `en`, `ru` | **Phase 1 — Schema Validation (`v1.4`) & `n=1` Exploratory Pilot:** Dual-table relational architecture (`cognitive_events.tsv` & `narrative_stylometry.tsv`) exploring multilingual code-switching, stylometry, and Sylheti tonogenesis using adapted proficiency baselines on high-resource control languages. | [Research Showcase Page](https://fahim-ling.github.io/audhd-psycholinguistics-lrl-showcase/) · [Showcase Repo](https://github.com/fahim-ling/audhd-psycholinguistics-lrl-showcase) |

> [!IMPORTANT]
> The core working repository (`audhd-psycholinguistics-lrl`) and underlying pilot logs remain strictly private for data integrity and privacy protection.

### 🛠️ Applied AI & Research Engineering Apps

| Application | Description | Access |
| :--- | :--- | :--- |
| **SYLHEX Strategist** | Interactive strategy and decision-support web application built with Google AI Studio *(source code maintained in a private repository)*. | [Launch Live App](https://sylhex-strategist.ai.studio/) |
| **SYLHEX Research** | Low-resource NLP and Sylheti linguistics research workspace built with Google AI Studio. | [Open Live Preview](https://aistudio.google.com/apps/a60b9bba-c937-4b04-a584-c7b060e9502d?fullscreenApplet=true&showPreview=true) *(Google AI Studio fullscreen preview — may require Google sign-in)* |

## 📐 Data Engineering & Methodological Standards

* **Pure Semantic Key (PSK) & Relational Indexing:** Uses hierarchical identifiers (`lXXXXX_vXX`, `sXXXXX_vXX`, `cXXXXX_eXX`, `nXXXXX_vXX`) to connect lexical concepts, parallel sentences, cognitive events, and stylometric samples cleanly without document drift.
* **Strict Missing-Value Policy (No Synthetic Imputation):** Unverified or missing linguistic forms and metadata cells are left strictly blank (`""` / `\t\t`) rather than filled with synthetic placeholders (`NaN`, `Null`, `N/A`) or fabricated entries.
* **Epistemic Transparency & Privacy Boundaries:** Single-case (`n=1`) exploratory pilot schemas are explicitly scoped for methodological validation and hypothesis generation—not clinical or population-level claims. Public repositories share frameworks, schemas, and anonymized demo samples (`CC BY-NC 4.0`), while raw working vaults remain strictly private.

## 🗂️ Portal Structure & Ecosystem Separation

* **`index.html`:** Search-engine and Schema.org (`JSON-LD`) optimized web frontend hosted at `https://fahim-ling.github.io/`.
* **`README.md`:** Human-readable academic index, methodological overview, and citation reference.
* **Privacy Architecture:** Public showcase and portal repositories remain strictly isolated from private Single Source of Truth (`SSOT`) datasets and automated backup vaults.

## 🚀 Ongoing Roadmap

* **Corpus Expansion:** Scaling the 5-way Sylheti parallel corpus with granular regional dialect (`Sylhet_Sadar`, `Sunamganj`, `Habiganj`, `Moulvibazar`, `Barak_Valley`, `Diaspora_UK`) and register annotations.
* **Schema & Baseline Refinement:** Iterative validation of the `v1.4` psycholinguistic schema and adapted proficiency baseline controls across multilingual production and comprehension tasks.
* **Academic Archiving:** Assigning permanent Digital Object Identifiers (DOIs) via Zenodo and integrating an ORCID iD for reproducible academic citation.

## 🤝 Collaboration & Contributing

* **Controlled Integrity:** To prevent data contamination and schema drift, repositories are maintained with strict access controls; unsolicited Pull Requests are not accepted without prior discussion.
* **Academic & Engineering Inquiries:** Researchers and engineering teams interested in low-resource NLP, Syloti Nagri digitization, or AI application development are welcome to connect via LinkedIn or GitHub.

## 🔗 Profiles & Verification

* **Research Portal:** [https://fahim-ling.github.io/](https://fahim-ling.github.io/)
* **GitHub (`fahim-ling`):** [https://github.com/fahim-ling](https://github.com/fahim-ling)
* **Hugging Face (`fahim-ling`):** [https://huggingface.co/fahim-ling](https://huggingface.co/fahim-ling)
* **LinkedIn:** [Fahim Ahmed](https://www.linkedin.com/in/fahim-ahmed-41124332b)

## 📜 License & Attribution

* **Portal Documentation, Schemas & Datasets:** Licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**. Non-commercial academic sharing and adaptation are permitted with explicit attribution to **Fahim Ahmed (`fahim-ling`)**.
* **Portal HTML/CSS Template Code:** Licensed under the **MIT License**.
* **Private Research Vaults & Raw Logs:** **All Rights Reserved**.

## 📋 Citation

If you reference this portal, methodological framework, or data architecture in your work, please cite it as follows:

**APA Format:**
> Ahmed, F. (2026). *Fahim Ahmed (fahim-ling) — Research & Portfolio Portal*. GitHub Pages. [https://fahim-ling.github.io/](https://fahim-ling.github.io/)

**BibTeX Format:**
```bibtex
@misc{ahmed2026portal,
  author       = {Ahmed, Fahim},
  title        = {Fahim Ahmed (fahim-ling) --- Research \& Portfolio Portal},
  year         = {2026},
  publisher    = {GitHub Pages},
  howpublished = {\url{https://fahim-ling.github.io/}}
}
```
