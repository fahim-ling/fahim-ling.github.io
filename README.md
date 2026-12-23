# Fahim Ahmed (`fahim-ling`) — Research & Portfolio Portal

> [!NOTE]
> **Live Portal:** https://fahim-ling.github.io/  
> **SYLHEX Website:** https://sylhex.pages.dev/  
> **Researcher:** **Fahim Ahmed** (*Ahmed, Fahim* · Handle: [`fahim-ling`](https://github.com/fahim-ling))  
> **Academic Status:** Undergraduate Linguistics Student *(Kursk State University, Russia)* · Low-Resource NLP Researcher · Founder of **SYLHEX**  
> **ORCID:** [0009-0001-5383-1081](https://orcid.org/0009-0001-5383-1081)  
> **Contact:** [`contact.fahim.ling@gmail.com`](mailto:contact.fahim.ling@gmail.com) · [LinkedIn](https://www.linkedin.com/in/fahim-ling)  
> **Licenses:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) *(Docs, Schemas & Datasets)* · [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) *(Validator Code & Track 2 Utilities)* · `MIT` *(Portal Source Code)*

This repository is the main index for my research and software projects (`fahim-ling.github.io`). I work on computational linguistics, low-resource NLP, stylometry, and AI evaluation, and I build small tools to manage my own data.

## Research Scope & Active Projects

I mostly work on **Sylheti (`syl`, Syloti Nagri `ꠍꠤꠟꠐꠤ ꠘꠣꠉꠞꠤ`, `U+A800–U+A82F`)**, putting together parallel datasets and annotation schemas by hand and checking each entry as I go. Alongside that, I look at multilingual code-switching, historical punctuation in Syloti Nagri manuscripts, and how AI models handle cross-cultural pragmatics. Everything listed here is still growing and gets updated as new data is checked.

### Research & Dataset Index

| Project & Repository | Languages / Scope | Current Stage & What It Covers | Public Links |
| :--- | :--- | :--- | :--- |
| **5-Way Multilingual Parallel Corpus** (`Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP`) | `syl` (Syloti Nagri `U+A800–U+A82F`, Bangla script, Scientific Romanization), `bn`, `en`, `ru`, `de` | **Initial Release & Ongoing Expansion:** Two TSV tables (**70:30 split**): `parallel_sentences.tsv` (`sXXXXX_vXX`) and `lexicons.tsv` (`lXXXXX_vXX`). Uses `snake_case` headers, blank cells (`""`) for missing values, and notes on dialect, register, domain, and Sylheti tone. | [Hugging Face](https://huggingface.co/datasets/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) · [GitHub](https://github.com/fahim-ling/Sylheti-Bangla-English-Russian-German-Parallel-Corpus-for-NLP) |
| **CogStyle: Cognitive-State Stylometry, Multilingual Code-Switching & Human-Energy-Aware AI Interaction** (`cog-style`) | `syl`, `bn`, `en`, `ru` | **Phase 1 — Schema `v1.5` & Exploratory `n=1` Pilot:** Three TSV tables (`cognitive_events.tsv`, `narrative_stylometry.tsv`, `ai_response_friction.tsv`) looking at psycholinguistics, AuDHD, and low-resource language use, plus logging non-crisis AI responses that miss context or drain energy. Validator scripts are under Apache-2.0. | [Showcase Page](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io%2Fcog-style%2F) · [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling%2Fcog-style) |
| **SylotiLens: Historical Punctuation and Scribal Stylometry in Syloti Nagri with OpenType Rendering Diagnostics and Tooling** (`syloti-lens`) | `syl` (Syloti Nagri `U+A800–U+A82F`) | **Dual-Track Active Schema:** **Track 1 (`schema/`, CC BY-NC 4.0):** 7-mark historical *Puthi* punctuation list (`꠨ ꠩ ꠪ ꠫ ⁕ । ॥`) and non-destructive normalization. **Track 2 (`rendering/`, Apache-2.0):** OpenType shaping checks and font test table for Hasanta (`U+A806`, `U+A82C`). | [Showcase Page](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io%2Fsyloti-lens%2F) · [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling%2Fsyloti-lens) |
| **PragmaFriction: Cross-Cultural Pragmatic Friction with Epistemic Reality-Check Schemas** (`pragma-friction`) | `syl`, `bn`, `en` (multilingual) | **Dual-Track Early Schema (`v0.2.0`):** **Track 1 (`schema/`, CC BY-NC 4.0):** Cross-cultural pragmatic friction cases, rebuttal probes, and model run logs. **Track 2 (`reality_check/`, Apache-2.0):** General claim and evidence schemas across 6 epistemic classes. | [Showcase Page](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io%2Fpragma-friction%2F) · [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling%2Fpragma-friction) |

> [!IMPORTANT]
> **Methodological Scope:** In **CogStyle**, “cognitive-state” only means **observable behavior, energy load, and writing patterns**, not clinical diagnosis or brain imaging (EEG/fMRI). The AI-friction log does not cover acute self-harm or medical emergencies; it only looks at everyday, high-pressure problem-solving. Working databases (`-db`) and backups (`-vault`) stay private (`All Rights Reserved`).

### Applied AI & Software Systems

| Application | Description | Access |
| :--- | :--- | :--- |
| **SYLHEX Research** | Web app I built to write, check, and sync my Sylheti (`syl`) lexicon, 5-way parallel corpus, and separate research labs (**NLP Lab**, **CogStyle Lab**, **SylotiLens Lab**, and **PragmaFriction Lab**). Includes Pure Semantic Key IDs, offline rule-based Syloti Nagri transliteration (`Nagril-T`) and tonal romanization (`Roman-T`), manual review queues, Google Drive backup, and GitHub Vault sync. *(Private source repository.)* | [Launch Live App](https://sylhex-research.ai.studio/) |
| **SYLHEX Strategist** | Offline-first personal workspace in English, Bengali, and Russian using a `Module → Section → Subsection` layout for study notes, Python workflows, drafting, prompt testing, red-teaming, and daily planning. *(Private source repository.)* | [Launch Live App](https://sylhex-strategist.ai.studio/) |
| **SYLHEX Rivet** *(Android · Local-First)* | Offline Android app for focus and daily routines. Combines Pomodoro timers (`25/5` and `50/10`), session goals, focus audio, habit, medication, and prayer tracking, and a task list stored on the device. Distributed via **SYLHEX Studio**. | [Download APK](https://github.com/fahim-ling/sylhex-studio/releases) |

## Core Capabilities, Languages & Background

* **Linguistics, AI & Technical Skills:** Corpus & Schema Design, Low-Resource NLP, Syloti Nagri / Unicode (`ꠍꠤꠟꠐ`), Stylometry & Code-Switching, System Auditing, Prompt Engineering & Red-Teaming, Python (Data Handling & TSV Validation), C (Foundations), HTML & Git/GitHub, Termux / CLI & Local LLM Testing, Hugging Face Datasets, AI-Assisted Prototyping, Translation (`EN / BN / RU`).
* **Languages:** Bengali (Native / C2), Sylheti (Native · `ꠍꠤꠟꠐꠤ ꠘꠣꠉꠞꠤ` · Historical Script), English (Fluent / B2+), Russian (Intermediate / B1), German (Beginner / A1), Arabic (Proficient Reading & Writing · Text Only), Latin (Intermediate Reading).
* **Academic & Teaching Background:**
  * **Bachelor’s in Linguistics** — Kursk State University (KSU), Russia *(2025 – Present)* · Coursework: English Linguistics, Phonetics, Morphology, Language Teaching Methods.
  * **Preparatory Program (Russian Language)** — Kursk State Agrarian University, Russia *(2024 – 2025)*.
  * **Higher Secondary Certificate (HSC · Humanities)** — Gobindagonj Abdul Haque Smrity College, Bangladesh *(2020 – 2022)*.
  * **Teaching & Communication (2022 – 2024):** Private English Tutor & Volunteer English Language Assistant in Bangladesh.

## Data Engineering & Methodological Standards

* **Pure Semantic Key (PSK) & Relational Indexing:** IDs like `lXXXXX_vXX`, `sXXXXX_vXX`, `cXXXXX_eXX`, `nXXXXX_vXX`, and `aXXXXX_rXX` link words, sentences, event logs, writing samples, and model test runs without breaking cross-references.
* **Blank Over Fillers:** If a cell is missing or not checked yet, I leave it blank (`""` / `\t\t`) instead of filling it with `NaN`, `null`, `N/A`, or unchecked machine translation.
* **Open-Core Licensing & Privacy Split:** Public repos share schemas, docs (`CC BY-NC 4.0`), and reusable validators or Track 2 tools (`Apache License 2.0`), while working databases (`-db`) and backups (`-vault`) stay private (`All Rights Reserved`).

## Portal Structure & Ecosystem Separation

* **`index.html`:** The main web page hosted at `https://fahim-ling.github.io/` with Schema.org (`JSON-LD`) metadata for search engines.
* **`README.md`:** A readable overview of my projects, methods, and citation details.
* **`sitemap.xml` & `robots.txt`:** Standard files for search engine indexing.

## Collaboration & Contributing

* **Controlled Integrity:** To keep the data consistent, please open an issue or email me before sending a Pull Request.
* **Academic & Engineering Inquiries:** If you work on low-resource NLP, Syloti Nagri, or AI evaluation and want to talk, feel free to email me or message me on LinkedIn.

## Profiles & Contact

* **SYLHEX Website:** https://sylhex.pages.dev/
* **Research Portal:** https://fahim-ling.github.io/
* **ORCID:** https://orcid.org/0009-0001-5383-1081
* **GitHub (`fahim-ling`):** https://github.com/fahim-ling
* **Hugging Face (`fahim-ling`):** https://huggingface.co/fahim-ling
* **LinkedIn:** https://www.linkedin.com/in/fahim-ling
* **Email:** [`contact.fahim.ling@gmail.com`](mailto:contact.fahim.ling@gmail.com)

## License & Attribution

* **Portal Documentation, Schemas & Datasets:** [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) with attribution to **Fahim Ahmed (`fahim-ling`)**.
* **Validation Scripts & Track 2 Utilities (`rendering/`, `reality_check/`):** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
* **Portal HTML/CSS Template Code:** `MIT` License.
* **Private Research Vaults & Raw Logs (`-db`, `-vault`):** **All Rights Reserved**.

## Citation

**APA Format:**
> Ahmed, F. (2026). *Fahim Ahmed (fahim-ling) — Research & Portfolio Portal*. GitHub Pages. https://fahim-ling.github.io/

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
