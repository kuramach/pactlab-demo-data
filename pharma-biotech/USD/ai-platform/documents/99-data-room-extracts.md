Helixa Biosciences Inc. — data-room extracts (synthetic demo data)

Each page reproduces one structured extract from this folder. All names and figures are fictional.
---page---
patent-schedule.csv — Patent families, products and expiry dates

family | product | jurisdiction | type | expiry
PF-01 | Product A | US | composition of matter | 2028-03-31
PF-01 | Product A | EP | composition of matter | 2028-06-30
PF-02 | Product A | US | formulation | 2033-11-30
PF-03 | Product B | US | method of use | 2033-08-31
---page---
pipeline.csv — Development pipeline: each programme's claimed phase and next milestone

programme | indication | phase | next_milestone | expected
PX-410 | Idiopathic pulmonary fibrosis | Phase 2 | Phase 2 interim data | 2027-Q4
PX-330 | Dry eye | Phase 1 | Phase 2 start | 2027-Q3
---page---
trial-registry.csv — Trial-registry records for the pipeline programmes, as filed

registry_id | programme | phase | status | start_date | primary_completion
CTR-2025-04101 | PX-410 | Phase 1 | recruiting | 2025-03-10 | 2027-02-28
CTR-2024-03301 | PX-330 | Phase 1 | completed | 2024-02-01 | 2026-06-30
---page---
obligations-model.csv — The seller's model of milestones, royalties and licence fees owed

obligation_id | counterparty | kind | trigger | amount | rate | expected
OB-01 | Brennick Biologics (synthetic) | milestone | Phase 3 start (PX-330) | 25000000.00 |  | 2029-Q1
OB-02 | Brennick Biologics (synthetic) | royalty | Net sales of PX-330 |  | 0.06 | 
OB-03 | Brennick Biologics (synthetic) | licence_fee |  | 250000.00 |  | Annually
---page---
rd-roster.csv — R&D roster by pseudonymous reference: programmes led and patent families as inventor

scientist_ref | function | programmes_led | patent_families
S-01 | Discovery chemistry | 2 | 3
S-02 | Clinical development | 0 | 0
S-03 | Formulation | 0 | 1
S-04 | Translational biology | 0 | 0
ML-01 | Machine learning | 0 | 0
---page---
pnl.csv — Profit and loss by fiscal year, FY2021 to FY2025

Line | FY2021 | FY2022 | FY2023 | FY2024 | FY2025
Royalty revenue | 5943024.97 | 6060015.83 | 6139138.95 | 6249344.62 | 6366413.53
Product supply revenue | 1584692.44 | 1674126.79 | 1770465.05 | 1885216.58 | 2005483.14
Licence fee revenue | 398267.52 | 418288.27 | 443068.39 | 471080.60 | 503798.58
Cost of product supply | 681417.75 | 719874.52 | 743595.32 | 791790.96 | 822248.09
Research and development | 22200000.00 | 21900000.00 | 22000000.00 | 22300000.00 | 22100000.00
Royalties paid to licensors | 174371.67 | 171201.05 | 175406.12 | 172112.84 | 177513.91
General and administrative | 1664456.84 | 1630486.18 | 1587007.75 | 1549015.52 | 1508868.19
---page---
dataset-register.csv — Dataset register: what each dataset is, its source, owner, licence and consent basis (metadata only)

dataset_id | name | kind | source | owner | licence | commercial_use | human_subjects | consent_basis | version | size | storage
DS-01 | Helixa kinase assay results | assay_results | in_house | Helixa Biosciences Inc. | Proprietary (company-owned) | yes | no |  | v7 | 480,000 records | Company cloud bucket (EU region)
DS-02 | Public protein structures extract | protein_structures | public | Public structure archive (synthetic) | CC0-1.0 | yes | no |  | 2026-06 | 1.2 TB | Company cloud bucket (EU region)
DS-03 | StructuraBase conformer library | compound_library | vendor | Structura Data Ltd (synthetic) | CC-BY-NC-4.0 | no | no |  | 3.1 | 9,000,000 conformers | Company cloud bucket (EU region)
DS-04 | Orrin screening data | assay_results | partner | Orrin Biopharma (synthetic) | Orrin platform collaboration agreement | yes | no |  | 2025-11 | 120,000 records | Partner environment
DS-05 | Tumour omics cohort | omics | partner | Northfield University Hospital (synthetic) | Data sharing agreement DSA-2023-04 | yes | yes | Broad research consent, ethics approval ETH-2023-117 (synthetic) | 2 | 2,400 samples | Partner trusted research environment
---page---
model-register.csv — Model register: purpose, training datasets, weights and licence, the validation claim and the lab evidence

model_id | name | purpose | commercial | training_datasets | weights | weights_licence | licence_source | owner | lead_ref | claim | claimed_hit_rate | lab_tested | lab_confirmed | lab_evidence
M-01 | HelixGen | generative design | yes | DS-01; DS-03 | in_house |  |  | Helixa Biosciences Inc. | ML-01 | A 32% hit rate on novel kinase binders | 0.32 | 50 | 4 | ASSAY-2025-031; ASSAY-2025-044
M-02 | HelixFold-tuned | structure prediction | yes | DS-02; DS-04 | third_party | Apache-2.0 | LICENSE file in the vendor model release v2.1 (synthetic) | Foldwise Consortium (synthetic) | ML-01 |  |  |  |  | 
M-03 | ADMET-Screen | ADMET | yes | DS-01; DS-05 | in_house |  |  | Helixa Biosciences Inc. | ML-02 | A 20% hit rate on hepatotoxicity flags | 0.20 | 40 | 9 | ASSAY-2026-007
M-04 | TargetRank | target identification | no | DS-05 | in_house |  |  | Helixa Biosciences Inc. | ML-01 |  |  |  |  |
