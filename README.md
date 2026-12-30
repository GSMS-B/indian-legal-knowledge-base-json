---
language:
- en
- hi
license: cc-by-4.0
tags:
- legal
- indian-law
- india-code
- gazette-of-india
- constitution-of-india
- criminal-law
- bns
- bnss
- bsa
- ipc
- crpc
- iea
- companies-act
- corporate-law
- income-tax
- securities-law
- banking-law
- labor-codes
- cyber-law
- data-privacy
- intellectual-property
- family-law
- environmental-law
- public-health
- legal-nlp
- legal-rag
- mcp
size_categories:
- 10K<n<100K
pretty_name: Indian Legal Knowledge Base (JSON Corpus)
task_categories:
- question-answering
- text-retrieval
- summarization
- zero-shot-classification
---

<div align="center">

# ⚖️ Indian Legal Knowledge Base (v3.2.1)
### Complete Structured JSON Corpus: 159 Files | 150 Primary Acts & Codes | 14,083 Sections

<p align="center">
  <b>The definitive, authoritative, machine-readable statutory corpus of India — featuring the complete 2026 Constitution of India, modern 2023 Criminal Codes (BNS, BNSS, BSA), historical repealed codes (IPC, CrPC, IEA), unified labor codes, direct taxation (Income-tax Act, 2025), securities regulations (SEBI & SCRA), telecommunications, and 140 specialized enactments spanning 1860–2026.</b>
</p>

<!-- Shields / Badges -->
[![Corpus Size](https://img.shields.io/badge/Corpus%20Size-159%20Files%20%7C%20150%20Acts%20%7C%2014%2C083%20Sections-blue.svg?style=for-the-badge&logo=balance-scale)](https://huggingface.co/datasets/GSMS-B/indian-legal-knowledge-base-json)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-amber.svg?style=for-the-badge)](https://creativecommons.org/licenses/by/4.0/)
[![Official Source](https://img.shields.io/badge/Source-Gazette%20of%20India%20%7C%20India%20Code-emerald.svg?style=for-the-badge)](https://www.indiacode.nic.in/)
[![Format](https://img.shields.io/badge/Format-JSON%20%2F%20JSONL-orange.svg?style=for-the-badge&logo=json)](https://huggingface.co/datasets/GSMS-B/indian-legal-knowledge-base-json)
[![MCP Space](https://img.shields.io/badge/%F0%9F%A4%97%20Space-Indian%20Legal%20MCP-red.svg?style=for-the-badge)](https://huggingface.co/spaces/GSMS-B/indian-legal-mcp)

[![Kaggle JSON](https://img.shields.io/badge/Kaggle-JSON%20Corpus-20BEFF.svg?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/gsmsb06/indian-legal-knowledge-base-json)
[![Kaggle PDF](https://img.shields.io/badge/Kaggle-PDF%20Corpus-20BEFF.svg?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/gsmsb06/indian-legal-knowledge-base-pdf)
[![Internet Archive](https://img.shields.io/badge/Internet%20Archive-JSON%20Corpus-262626.svg?style=for-the-badge&logo=internetarchive&logoColor=white)](https://archive.org/details/indian-legal-knowledge-base-json)
[![Zenodo Concept DOI](https://img.shields.io/badge/DOI%20%28Latest%29-10.5281%2Fzenodo.25677267-blue.svg?style=for-the-badge&logo=zenodo)](https://doi.org/10.5281/zenodo.25677267)
[![Zenodo v3.2.1 DOI](https://img.shields.io/badge/DOI%20%28v3.2.1%29-10.5281%2Fzenodo.25780007-16A34A.svg?style=for-the-badge&logo=zenodo)](https://doi.org/10.5281/zenodo.25780007)
[![Zenodo v3.2.0 DOI](https://img.shields.io/badge/DOI%20%28v3.2.0%29-10.5281%2Fzenodo.25705182-0A66C2.svg?style=for-the-badge&logo=zenodo)](https://doi.org/10.5281/zenodo.25705182)
[![Zenodo v3.1.0 DOI](https://img.shields.io/badge/DOI%20%28v3.1.0%29-10.5281%2Fzenodo.25677268-6C757D.svg?style=for-the-badge&logo=zenodo)](https://doi.org/10.5281/zenodo.25677268)
[![PyPI: indian-legal](https://img.shields.io/badge/PyPI-indian--legal-3775A9.svg?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/indian-legal/)

<br>

<img src="assets/json_knowledge_base_poster.png" alt="Indian Legal Knowledge Base Poster" width="100%" />

</div>

---

> ### 🔗 Ecosystem Navigation
> - 🐍 **Python Package & CLI (`indian-legal` on PyPI):** **[`pip install indian-legal`](https://pypi.org/project/indian-legal/)** — Want **all 917 Indian Central Acts (40,679 sections)** instead of just this 150-Act collection? This knowledge base is **used inside** the expanded **[Indian Legal: Central Acts Corpus](https://doi.org/10.5281/zenodo.25781126)** and its companion offline Python library (`indian-legal` with SQLite FTS5 search, criminal law comparisons, and CSV/JSON/JSONL export).
> - 📦 **Expanded 917-Act Central Acts Corpus:** **[GitHub](https://github.com/GSMS-B/indian-legal-central-acts-corpus)** | **[Hugging Face](https://huggingface.co/datasets/GSMS-B/indian-legal-central-acts-corpus)** | **[Kaggle](https://www.kaggle.com/datasets/gsmsb06/indian-legal-central-acts-corpus)** | **[Zenodo Latest (`25781126`)](https://doi.org/10.5281/zenodo.25781126)** | **[v2.3.3 (`25781127`)](https://doi.org/10.5281/zenodo.25781127)**
> - 🤗 **Hugging Face (JSON Corpus):** **[GSMS-B/indian-legal-knowledge-base-json](https://huggingface.co/datasets/GSMS-B/indian-legal-knowledge-base-json)**
> - 📜 **Hugging Face (PDF Corpus):** **[GSMS-B/indian-legal-knowledge-base-pdf](https://huggingface.co/datasets/GSMS-B/indian-legal-knowledge-base-pdf)** — Original Gazette of India, India Code, and source PDF publications.
> - 📊 **Kaggle (JSON Corpus):** **[gsmsb06/indian-legal-knowledge-base-json](https://www.kaggle.com/datasets/gsmsb06/indian-legal-knowledge-base-json)**
> - 📑 **Kaggle (PDF Corpus):** **[gsmsb06/indian-legal-knowledge-base-pdf](https://www.kaggle.com/datasets/gsmsb06/indian-legal-knowledge-base-pdf)**
> - 🐙 **GitHub Mirrors:** **[JSON Repo](https://github.com/GSMS-B/indian-legal-knowledge-base-json)** | **[PDF Repo](https://github.com/GSMS-B/indian-legal-knowledge-base-pdf)**
> - 🏛️ **Zenodo Archive (This 150-Act KB DOIs):** **[Latest — `25677267`](https://doi.org/10.5281/zenodo.25677267)** | **[v3.2.1 — `25780007`](https://doi.org/10.5281/zenodo.25780007)** | **[v3.2.0 — `25705182`](https://doi.org/10.5281/zenodo.25705182)** | **[v3.1.0 — `25677268`](https://doi.org/10.5281/zenodo.25677268)**
> - 🗄️ **Internet Archive Mirror:** **[indian-legal-knowledge-base-json](https://archive.org/details/indian-legal-knowledge-base-json)**
> - ⚡ **Live Model Context Protocol (MCP) Server:** Connect this corpus directly to Claude, ChatGPT, Cursor, or any agentic system using the **[Indian Legal MCP Server](https://huggingface.co/spaces/GSMS-B/indian-legal-mcp)**.

---

## 📖 Overview

The **Indian Legal Knowledge Base (JSON Corpus)** is an open-access, research-grade legal dataset curated for Natural Language Processing (NLP), Large Language Model (LLM) fine-tuning, Retrieval-Augmented Generation (RAG), statutory reranking, and agentic legal tools.

Unlike raw or unstructured web scrapes, every section in this dataset has been extracted and normalized into a consistent schema with:
- **Exact chapter grouping, numerical ordering, and official headnotes.**
- **Accurate legislative coverage** (including the modern criminal law reform effective July 1, 2024 and direct tax modernization under the Income-tax Act, 2025).
- **Re-parsed legacy enactments (`IPC`, `CRPC`, `IEA`, `MVA`, `NIA`)** rebuilt from PDF sources and consolidated into `sections.json` (14,083 total sections).
- **2,629 audited, bidirectional concordance mappings** cross-referencing old and new criminal provisions (`IPC` ⇄ `BNS`, `CrPC` ⇄ `BNSS`, `IEA` ⇄ `BSA`).
- **Complete constitutional framework** (2026 edition, incorporating the 106th Constitutional Amendment Act, 506 articles JSONL records, 12 Schedules, and 3 Appendices).

---

## 📚 What is Included?

The repository contains **159 structured data files** in `raw_acts/` plus the master consolidated file `sections.json`:

1. **Master Consolidated File (`sections.json`)**: `21.00 MiB` (`22.02 MB`) containing all **14,083 sections across all 150 statutes** with uniform keys:
   `act_code`, `chapter_number`, `chapter_title`, `section_number`, `section_title`, `text` (tracked via Git LFS).
2. **149 Individual Statute Files**: Standalone JSON files for each statutory Act/Code with clean Roman chapters and sections (together with `constitution_of_india.json` below, totaling **150 primary enactments**).
3. **6 Criminal Concordance Mapping Tables (2,629 total records, audited & corrected)**: Bi-directional section-to-section crosswalks with uniform keys (`id`, `lookup_key`, `status`, `mapping_statement`, `source`, `target`):
   - `bns_to_ipc.json` (544 records) & `ipc_to_bns.json` (569 records) — Bharatiya Nyaya Sanhita, 2023 $\leftrightarrow$ Indian Penal Code, 1860
   - `bnss_to_crpc.json` (583 records) & `crpc_to_bnss.json` (557 records) — Bharatiya Nagarik Suraksha Sanhita, 2023 $\leftrightarrow$ Code of Criminal Procedure, 1973
   - `bsa_to_iea.json` (186 records) & `iea_to_bsa.json` (190 records) — Bharatiya Sakshya Adhiniyam, 2023 $\leftrightarrow$ Indian Evidence Act, 1872
4. **4 Constitutional Data Files**:
   - `constitution_of_india.json` (complete nested Constitution of India, 2026 edition)
   - `constitution_of_india_articles.jsonl` (506 records: Preamble plus numbered and inserted lettered Articles)
   - `constitution_of_india_schedules.jsonl` (All 12 Schedules)
   - `constitution_of_india_appendices.jsonl` (All 3 Appendices)

> **Source Note:** `MVA` (15 Aug 2026 ed.), `NIA`, the Constitution of India, and the remaining modern statutes were parsed from official **India Code** (`indiacode.nic.in`) / **Gazette of India** PDFs. The three repealed criminal codes (`IPC`, `CRPC`, and `IEA`) were parsed from publicly available consolidated web PDFs (not downloaded directly from India Code); see the respective individual dataset cards for edition notes. Concordance tables are derived from the official **NCRB Sankalan** portal tables.

---

## 📁 Repository Structure

```text
├── sections.json                              # Master consolidated file (21.00 MiB, Git LFS) — 14,083 sections across 150 Acts
├── LICENSE                                    # Creative Commons Attribution 4.0 International (CC BY 4.0)
├── .zenodo.json                               # Zenodo archival & DOI metadata
├── README.md                                  # Complete dataset documentation & catalogue
├── raw_acts/                                  # 159 structured JSON/JSONL files
│   ├── bharatiya_nyaya_sanhita_2023.json
│   ├── bharatiya_nagarik_suraksha_sanhita_2023.json
│   ├── bharatiya_sakshya_adhiniyam_2023.json
│   ├── income_tax_act_2025.json
│   ├── the_companies_act_2013.json
│   ├── ... (149 individual Act/Code JSON files)
│   ├── bns_to_ipc.json                        # BNS (2023) -> IPC (1860) (544 records)
│   ├── ipc_to_bns.json                        # IPC (1860) -> BNS (2023) (569 records)
│   ├── bnss_to_crpc.json                      # BNSS (2023) -> CrPC (1973) (583 records)
│   ├── crpc_to_bnss.json                      # CrPC (1973) -> BNSS (2023) (557 records)
│   ├── bsa_to_iea.json                        # BSA (2023) -> IEA (1872) (186 records)
│   ├── iea_to_bsa.json                        # IEA (1872) -> BSA (2023) (190 records)
│   ├── constitution_of_india.json             # Complete nested Constitution of India (2026 edition)
│   ├── constitution_of_india_articles.jsonl   # 506 records (Preamble + Articles)
│   ├── constitution_of_india_schedules.jsonl  # 12 Schedules (First to Twelfth)
│   └── constitution_of_india_appendices.jsonl # 3 Appendices (I, II, III)
└── assets/
    └── json_knowledge_base_poster.png         # Repository visual graphic
```

---

## 📚 Complete Catalogue of Covered Acts (102 Core Statutes in 13 Domains + 48 Central Acts, 2020–2026 Below)

| Domain | Act Code | Official Statute Name | Enacted | Total Sections |
|---|---|---|:---:|:---:|
| **Criminal Law & Penal Statutes** | `ARMS` | Arms Act, 1959 | 1959 | 48 |
|  | `BNS` | Bharatiya Nyaya Sanhita, 2023 | 2023 | 358 |
|  | `BNSS` | Bharatiya Nagarik Suraksha Sanhita, 2023 | 2023 | 531 |
|  | `BSA` | Bharatiya Sakshya Adhiniyam, 2023 | 2023 | 170 |
|  | `CONTEMPT_COURTS` | Contempt of Courts Act, 1971 | 1971 | 24 |
|  | `CRPC` | Code of Criminal Procedure, 1973 *(Repealed)* | 1973 | 534 |
|  | `DPA` | Dowry Prohibition Act, 1961 | 1961 | 12 |
|  | `IEA` | Indian Evidence Act, 1872 *(Repealed)* | 1872 | 185 |
|  | `IPC` | Indian Penal Code, 1860 *(Repealed)* | 1860 | 567 |
|  | `NDPS` | Narcotic Drugs and Psychotropic Substances Act, 1985 | 1985 | 127 |
|  | `PCA` | Prevention of Corruption Act, 1988 | 1988 | 35 |
|  | `PMLA` | Prevention of Money Laundering Act, 2002 | 2002 | 81 |
|  | `POCSO` | Protection of Children from Sexual Offences Act, 2012 | 2012 | 47 |
|  | `UAPA` | Unlawful Activities (Prevention) Act, 1967 | 1967 | 67 |
| **Constitutional Law & Public Administration** | `ADVOCATES` | Advocates Act, 1961 | 1961 | 85 |
|  | `ATA` | Administrative Tribunals Act, 1985 | 1985 | 41 |
|  | `COI` | Constitution of India (2026 Edition) | 1950 | 507 |
|  | `LSAA` | Legal Services Authorities Act, 1987 | 1987 | 38 |
|  | `PCRA` | Protection of Civil Rights Act, 1955 | 1955 | 23 |
|  | `PHRA` | Protection of Human Rights Act, 1993 | 1993 | 45 |
|  | `RPA` | Representation of the People Act, 1951 | 1951 | 196 |
|  | `RTI` | Right to Information Act, 2005 | 2005 | 31 |
|  | `SCST` | Scheduled Castes and Scheduled Tribes (Prevention of Atrocities) Act, 1989 | 1989 | 26 |
| **Commercial, Corporate & Financial Law** | `ACA` | Arbitration and Conciliation Act, 1996 | 1996 | 92 |
|  | `CA` | Companies Act, 2013 | 2013 | 517 |
|  | `CHIT` | Chit Funds Act, 1982 | 1982 | 90 |
|  | `COMMERCIAL_COURTS` | Commercial Courts Act, 2015 | 2015 | 26 |
|  | `COMPETITION` | Competition Act, 2002 | 2002 | 95 |
|  | `CPA` | Consumer Protection Act, 2019 | 2019 | 107 |
|  | `IBC` | Insolvency and Bankruptcy Code, 2016 | 2016 | 281 |
|  | `IPA` | Indian Partnership Act, 1932 | 1932 | 74 |
|  | `LLP` | Limited Liability Partnership Act, 2008 | 2008 | 88 |
|  | `MSMED` | Micro, Small and Medium Enterprises Development Act, 2006 | 2006 | 32 |
|  | `RERA` | Real Estate (Regulation and Development) Act, 2016 | 2016 | 92 |
|  | `SCRA` | Securities Contracts (Regulation) Act, 1956 | 1956 | 78 |
|  | `SEBI` | Securities and Exchange Board of India Act, 1992 | 1992 | 92 |
|  | `SGA` | Sale of Goods Act, 1930 | 1930 | 67 |
| **Banking, Finance & Revenue** | `BRA` | Banking Regulation Act, 1949 | 1949 | 131 |
|  | `CGST` | Central Goods and Services Tax Act, 2017 | 2017 | 190 |
|  | `CUSTOMS` | Customs Act, 1962 | 1962 | 278 |
|  | `FCRA` | Foreign Contribution (Regulation) Act, 2010 | 2010 | 56 |
|  | `FEMA` | Foreign Exchange Management Act, 1999 | 1999 | 52 |
|  | `IGST` | Integrated Goods and Services Tax Act, 2017 | 2017 | 28 |
|  | `INSURANCE` | Insurance Act, 1938 | 1938 | 263 |
|  | `IRDAI` | Insurance Regulatory and Development Authority Act, 1999 | 1999 | 39 |
|  | `ITA` | Income-tax Act, 2025 | 2025 | 536 |
|  | `NIA` | Negotiable Instruments Act, 1881 | 1881 | 155 |
|  | `PBPTA` | Prohibition of Benami Property Transactions Act, 1988 | 1988 | 75 |
|  | `PSSA` | Payment and Settlement Systems Act, 2007 | 2007 | 42 |
|  | `RBI` | Reserve Bank of India Act, 1934 | 1934 | 132 |
|  | `RDBA` | Recovery of Debts and Bankruptcy Act, 1993 | 1993 | 45 |
|  | `SARFAESI` | SARFAESI Act, 2002 | 2002 | 61 |
|  | `STAMP` | Indian Stamp Act, 1899 | 1899 | 97 |
| **Civil Procedure, Contracts & Property** | `CPC` | Code of Civil Procedure, 1908 | 1908 | 171 |
|  | `EASEMENTS` | Indian Easements Act, 1882 | 1882 | 64 |
|  | `ICA` | Indian Contract Act, 1872 | 1872 | 268 |
|  | `LA` | Limitation Act, 1963 | 1963 | 32 |
|  | `MVA` | Motor Vehicles Act, 1988 | 1988 | 257 |
|  | `REGISTRATION` | Registration Act, 1908 | 1908 | 96 |
|  | `RFCTLARR` | Right to Fair Compensation & Transparency in Land Acquisition (RFCTLARR) Act, 2013 | 2013 | 114 |
|  | `SRA` | Specific Relief Act, 1963 | 1963 | 48 |
|  | `TPA` | Transfer of Property Act, 1882 | 1882 | 148 |
| **Unified Labor Codes** | `CALPRA` | Child and Adolescent Labour (Prohibition and Regulation) Act, 1986 | 1986 | 29 |
|  | `COW` | Code on Wages, 2019 | 2019 | 69 |
|  | `CSS` | Code on Social Security, 2020 | 2020 | 164 |
|  | `IRC` | Industrial Relations Code, 2020 | 2020 | 100 |
|  | `OSH` | Occupational Safety, Health and Working Conditions Code, 2020 | 2020 | 143 |
| **Cyber, Technology, Telecom & Identity** | `AADHAAR` | Aadhaar (Targeted Delivery of Financial and Other Subsidies) Act, 2016 | 2016 | 69 |
|  | `DPDPA` | Digital Personal Data Protection Act, 2023 | 2023 | 41 |
|  | `IT_ACT` | Information Technology Act, 2000 | 2000 | 125 |
|  | `TELECOM` | Telecommunications Act, 2023 | 2023 | 62 |
| **Intellectual Property Rights (IPR)** | `COPYRIGHT` | Copyright Act, 1957 | 1957 | 105 |
|  | `DESIGNS` | Designs Act, 2000 | 2000 | 48 |
|  | `GI` | Geographical Indications of Goods (Registration and Protection) Act, 1999 | 1999 | 89 |
|  | `PATENTS` | Patents Act, 1970 | 1970 | 175 |
|  | `TRADEMARKS` | Trade Marks Act, 1999 | 1999 | 169 |
| **Family & Personal Laws** | `FCA` | Family Courts Act, 1984 | 1984 | 23 |
|  | `GWA` | Guardians and Wards Act, 1890 | 1890 | 55 |
|  | `HAMA` | Hindu Adoptions and Maintenance Act, 1956 | 1956 | 30 |
|  | `HMA` | Hindu Marriage Act, 1955 | 1955 | 37 |
|  | `HSA` | Hindu Succession Act, 1956 | 1956 | 31 |
|  | `ISA` | Indian Succession Act, 1925 | 1925 | 392 |
|  | `MWPRDA` | Muslim Women (Protection of Rights on Divorce) Act, 1986 | 1986 | 7 |
|  | `MWPRMA` | Muslim Women (Protection of Rights on Marriage) Act, 2019 | 2019 | 8 |
|  | `PCMA` | Prohibition of Child Marriage Act, 2006 | 2006 | 21 |
|  | `SMA` | Special Marriage Act, 1954 | 1954 | 57 |
| **Environmental & Green Law** | `AIR` | Air (Prevention and Control of Pollution) Act, 1981 | 1981 | 62 |
|  | `EPA` | Environment (Protection) Act, 1986 | 1986 | 37 |
|  | `NGT` | National Green Tribunal Act, 2010 | 2010 | 39 |
|  | `VSA` | Van (Sanrakshan Evam Samvardhan) Adhiniyam, 1980 | 1980 | 10 |
|  | `WATER` | Water (Prevention and Control of Pollution) Act, 1974 | 1974 | 75 |
|  | `WPA` | Wild Life (Protection) Act, 1972 | 1972 | 162 |
| **Public Health, Healthcare & Food Safety** | `DCA` | Drugs and Cosmetics Act, 1940 | 1940 | 88 |
|  | `FSSA` | Food Safety and Standards Act, 2006 | 2006 | 101 |
|  | `MHA` | Mental Healthcare Act, 2017 | 2017 | 126 |
| **Social Protection, Education & Human Welfare** | `DV` | Protection of Women from Domestic Violence Act, 2005 | 2005 | 37 |
|  | `JJ` | Juvenile Justice (Care and Protection of Children) Act, 2015 | 2015 | 112 |
|  | `MWPSC` | Maintenance and Welfare of Parents and Senior Citizens Act, 2007 | 2007 | 32 |
|  | `POSH` | Sexual Harassment of Women at Workplace (Prevention, Prohibition and Redressal) Act, 2013 | 2013 | 30 |
|  | `RPWDA` | Rights of Persons with Disabilities Act, 2016 | 2016 | 102 |
|  | `RTE` | Right of Children to Free and Compulsory Education Act, 2009 | 2009 | 39 |
| **Energy, Infrastructure & Public Utilities** | `EA` | Electricity Act, 2003 | 2003 | 188 |

---

## 🆕 Newly Added Central Acts (2020–2026) — 48 Acts, 1,907 Sections (v3.2.0)

All 48 enactments below were parsed cleanly from **official India Code** (`indiacode.nic.in`) PDFs (with diagonal watermarks, running headers/footers, and footnote blocks stripped) and achieve **100.0% blueprint completeness** against their `ARRANGEMENT OF SECTIONS`.

| Year | Act Code | Official Statute Name | Total Sections |
|:---:|---|---|---:|
| 2026 | `BBEA_2026` | Bankers' Books Evidence Act | 16 |
| 2026 | `CAPF_GA_2026` | Central Armed Police Forces (General Administration) Act | 8 |
| 2026 | `DELIMITATION_2026` | Delimitation Act | 14 |
| 2026 | `KERALA_NAME_2026` | Kerala (Alteration of Name) Act | 10 |
| 2026 | `TRIB_REFORMS_2026` | Tribunals Reforms Act | 24 |
| 2025 | `BILLS_LADING_2025` | Bills of Lading Act | 6 |
| 2025 | `BOILERS_2025` | Boilers Act | 45 |
| 2025 | `COGSA_2025` | Carriage of Goods by Sea Act | 12 |
| 2025 | `COASTAL_SHIP_2025` | Coastal Shipping Act | 42 |
| 2025 | `HSNSC_CESS_2025` | Health Security Se National Security Cess Act | 39 |
| 2025 | `IMMIGRATION_2025` | Immigration and Foreigners Act | 36 |
| 2025 | `PORTS_2025` | Indian Ports Act | 86 |
| 2025 | `MSA_2025` | Merchant Shipping Act | 326 |
| 2025 | `WAKF_REPEAL_2025` | Mussalman Wakf (Repeal) Act | 2 |
| 2025 | `NSG_2025` | National Sports Governance Act | 38 |
| 2025 | `ONLINE_GAMING_2025` | Promotion and Regulation of Online Gaming Act | 20 |
| 2025 | `AIRCRAFT_OBJ_2025` | Protection of Interests in Aircraft Objects Act | 12 |
| 2025 | `GOA_ST_2025` | Readjustment of Representation of Scheduled Tribes in Assembly Constituencies of the State of Goa Act | 8 |
| 2025 | `RAA_2025` | Repealing and Amending Act | 4 |
| 2025 | `TRIBHUVAN_UNI_2025` | Tribhuvan Sahkari University Act | 53 |
| 2025 | `VBG_RAMG_2025` | Viksit Bharat—Guarantee for Rozgar And Ajeevika Mission (Gramin): VB—G RAM G Act | 37 |
| 2024 | `BVA_2024` | Bharatiya Vayuyan Adhiniyam | 43 |
| 2024 | `PUB_EXAM_2024` | Public Examinations (Prevention of Unfair Means) Act | 21 |
| 2023 | `ANRF_2023` | Anusandhan National Research Foundation Act | 27 |
| 2023 | `CEC_EC_2023` | Chief Election Commissioner and Other Election Commissioners (Appointment, Conditions of Service and Term of Office) Act | 21 |
| 2023 | `ISO_2023` | Inter-Services Organisations (Command, Control and Discipline) Act | 15 |
| 2023 | `MEDIATION_2023` | Mediation Act | 65 |
| 2023 | `NDC_2023` | National Dental Commission Act | 59 |
| 2023 | `NNMC_2023` | National Nursing and Midwifery Commission Act | 57 |
| 2023 | `POST_OFFICE_2023` | Post Office Act | 16 |
| 2023 | `PRP_2023` | Press and Registration of Periodicals Act | 22 |
| 2023 | `PCT_2023` | Provisional Collection of Taxes Act | 6 |
| 2023 | `RAA_2023` | Repealing and Amending Act | 4 |
| 2022 | `CRPI_2022` | Criminal Procedure (Identification) Act | 10 |
| 2022 | `ANTARCTIC_2022` | Indian Antarctic Act | 58 |
| 2022 | `MAP_2022` | Maritime Anti-Piracy Act | 15 |
| 2022 | `NADA_2022` | National Anti-Doping Act | 35 |
| 2021 | `ART_2021` | Assisted Reproductive Technology (Regulation) Act | 46 |
| 2021 | `CAQM_2021` | Commission for Air Quality Management in National Capital Region and Adjoining Areas Act | 31 |
| 2021 | `DAM_SAFETY_2021` | Dam Safety Act | 56 |
| 2021 | `FARM_REPEAL_2021` | Farm Laws Repeal Act | 3 |
| 2021 | `INLAND_VESSELS_2021` | Inland Vessels Act | 115 |
| 2021 | `MPA_2021` | Major Port Authorities Act | 76 |
| 2021 | `MAN_2021` | Marine Aids to Navigation Act | 54 |
| 2021 | `NABFID_2021` | National Bank for Financing Infrastructure and Development Act | 48 |
| 2021 | `NCAHP_2021` | National Commission for Allied and Healthcare Professions Act | 71 |
| 2021 | `NIFTEM_2021` | National Institutes of Food Technology, Entrepreneurship and Management Act | 41 |
| 2021 | `SURROGACY_2021` | Surrogacy (Regulation) Act | 54 |
| **Total** | **48 Acts** | **Added in v3.2.0** | **1,907** |

---

## 🏛️ Domain Breakdown Summary (150 Acts, 14,083 Sections)

| Category / Domain | Statutes Count | Total Sections |
|---|:---:|:---:|
| Criminal Law & Penal Statutes | 14 | 2,786 |
| Constitutional Law & Public Administration | 9 | 992 |
| Commercial, Corporate & Financial Law | 14 | 1,731 |
| Banking, Finance & Revenue | 16 | 2,180 |
| Civil Procedure, Contracts & Property | 9 | 1,198 |
| Unified Labor Codes | 5 | 505 |
| Cyber, Technology, Telecom & Identity | 4 | 297 |
| Intellectual Property Rights (IPR) | 5 | 586 |
| Family & Personal Laws | 10 | 661 |
| Environmental & Green Law | 6 | 385 |
| Public Health, Healthcare & Food Safety | 3 | 315 |
| Social Protection, Education & Human Welfare | 6 | 352 |
| Energy, Infrastructure & Public Utilities | 1 | 188 |
| *Subtotal (Core 102 Acts)* | *102* | *12,176* |
| Newly Added Central Acts (2020–2026) | 48 | 1,907 |
| **Grand Total** | **150** | **14,083** |

---

## 📊 Usage in Python

```python
import json

# Load master consolidated corpus (14,083 sections)
with open("sections.json", "r", encoding="utf-8") as f:
    corpus = json.load(f)

print(f"Total sections loaded: {len(corpus)}")

# Query provisions for a specific statute (e.g., SEBI Act, 1992)
sebi_sections = [s for s in corpus if s["act_code"] == "SEBI"]
print(f"SEBI Act sections: {len(sebi_sections)}")

# Load a bidirectional criminal concordance table (e.g., IPC -> BNS)
with open("raw_acts/ipc_to_bns.json", "r", encoding="utf-8") as f:
    ipc_to_bns = json.load(f)

print(f"IPC -> BNS mapping records: {len(ipc_to_bns)}")
```

---

## 📝 Changelog

- **v3.2.1 (2026-12-30):** Zenodo re-upload with resolved Git LFS files (`sections.json` and poster) replacing pointer files, plus top-level `mappings.jsonl` and `mappings.json.zip` for convenience (no changes to any statutory text or counts).
- **v3.2.0 (2026-12-28):** Added **48 Central Acts enacted between 2020 and 2026** (**1,907 new sections**) parsed from official India Code PDFs (100.0% blueprint completeness; watermark, header/footer, and footnote removal). Rebuilt `sections.json` with `indent=2` formatting (**14,083 sections**, **150 unique uppercase `act_code`s**, **159 files** in `raw_acts/`).
- **v3.1.0 (2026-12-27):** Re-parsed `IPC`, `CRPC`, `IEA`, `MVA` (15 Aug 2026 ed.), and `NIA`; audited/corrected `ipc_to_bns.json` & `bns_to_ipc.json`; removed duplicate `CONSTITUTION_DATASET.json`; added CC BY 4.0 `LICENSE` and `.zenodo.json` (Zenodo archive minted).

---

## ⚖️ Legal Disclaimer

> **Important Notice:** This dataset is provided strictly for academic research, legal NLP, RAG benchmarks, and informational purposes. While modern enactments and the Constitution of India were sourced from official government gazettes and India Code repositories (and repealed colonial codes `IPC`, `CRPC`, and `IEA` from publicly available consolidated web PDFs), this corpus does **not** constitute formal legal advice. For active litigation, commercial contracts, or compliance filings, always consult licensed advocates and cross-verify with the official Gazette of India (`indiacode.nic.in`).

## 👤 Curator & Citation

Curated with dedication by **Ganasyam Mani Sankar Bugatha (`GSMS-B`)**.

- **All Versions (Concept DOI — always latest):** `https://doi.org/10.5281/zenodo.25677267`
- **Current Release (v3.2.1 Version DOI, Dec 30, 2026):** `https://doi.org/10.5281/zenodo.25780007`
- **Previous Release (v3.2.0 Version DOI, Dec 28, 2026):** `https://doi.org/10.5281/zenodo.25705182`
- **Previous Release (v3.1.0 Version DOI, Dec 27, 2026):** `https://doi.org/10.5281/zenodo.25677268`

**Plain-text citation:**  
Bugatha, G. M. S. (GSMS-B). (2026). *Indian Legal Knowledge Base: Structured JSON Corpus of Indian Acts and Codes* (Version v3.2.1). Zenodo. https://doi.org/10.5281/zenodo.25780007

```bibtex
@dataset{indian_legal_knowledge_base_2026,
  author       = {Bugatha, Ganasyam Mani Sankar},
  title        = {Indian Legal Knowledge Base: Structured JSON Corpus of Indian Acts and Codes},
  year         = {2026},
  publisher    = {Zenodo / Hugging Face},
  version      = {v3.2.1},
  doi          = {10.5281/zenodo.25780007},
  url          = {https://doi.org/10.5281/zenodo.25677267},
  note         = {Maintained independently by GSMS-B. Concept DOI (always latest): 10.5281/zenodo.25677267. Previous versions: v3.2.0 (10.5281/zenodo.25705182), v3.1.0 (10.5281/zenodo.25677268). Used inside the expanded 917-Act Central Acts Corpus (DOI: 10.5281/zenodo.25781126) and indian-legal PyPI package (https://pypi.org/project/indian-legal/).}
}
```

---

<div align="center">

## 👨‍💻 Created & Curated by **Ganasyam Mani Sankar Bugatha (`GSMS-B`)**

**Built with dedication for Indian Legal AI Researchers, NLP Practitioners, and Legal Scholars Worldwide.**

[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-GSMS--B-orange.svg?style=for-the-badge)](https://huggingface.co/GSMS-B)
[![Kaggle](https://img.shields.io/badge/Kaggle-gsmsb06-20BEFF.svg?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/gsmsb06)
[![GitHub](https://img.shields.io/badge/GitHub-GSMS--B-181717.svg?style=for-the-badge&logo=github)](https://github.com/GSMS-B)
[![Live MCP Server](https://img.shields.io/badge/Model%20Context%20Protocol-Indian%20Legal%20MCP-blue.svg?style=for-the-badge)](https://huggingface.co/spaces/GSMS-B/indian-legal-mcp)
[![PyPI: indian-legal](https://img.shields.io/badge/PyPI-indian--legal-3775A9.svg?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/indian-legal/)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25677267-0A66C2.svg?style=for-the-badge&logo=zenodo)](https://doi.org/10.5281/zenodo.25677267)
[![Internet Archive](https://img.shields.io/badge/Internet%20Archive-Mirror-262626.svg?style=for-the-badge&logo=internetarchive&logoColor=white)](https://archive.org/details/indian-legal-knowledge-base-json)

*“Empowering democratic access to the laws of India through open, authoritative, and structured AI intelligence.”*

</div>
