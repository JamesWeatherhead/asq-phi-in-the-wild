# ASQ-PHI research impact log

This log tracks public works that cite the [ASQ-PHI paper](https://doi.org/10.1016/j.dib.2026.112586) and projects that use its [dataset](https://doi.org/10.17632/csz5dzp7nx.1). A paper citation requires an identifiable reference to the *Data in Brief* article. A dataset DOI, a code reference or the name “ASQ-PHI” alone does not establish a scholarly citation. The [reuse map](https://jamesweatherhead.github.io/asq-phi-in-the-wild/) groups related versions, papers, code and model cards into one external project.

## November 29, 2026

### Cross-platform follow-up

The expanded search brings the map to **27 external reuse projects**: 22 evaluations or corpus analyses, four software integrations and one methodological adaptation. It found three projects beyond the 24 in the first pass:

| Project | Evidence of reuse |
| --- | --- |
| PII-Shield · September 14 | Measured unpaired apostrophes in ASQ-PHI to assess a scanner change. The reported 20% refers to queries containing the punctuation pattern. [Merged pull request](https://github.com/pii-shield/pii-shield/pull/198) |
| RedactBench · November 3 | Implemented a pinned importer for a default subset of 160 positive queries and 40 hard negatives in a public draft branch. [Versioned runbook](https://github.com/daniele21/experiments/blob/b4a4ced9e54b2d0d0a883c4ac32333b19a0a9f0c/experiments/redactguard-local-anonymization/MEDICAL_GOLD_BENCHMARKS.md) |
| VecShield · November 12 | Compared four detector configurations on all 1,051 queries and reported how often each flagged the 219 hard negatives. [Scores by configuration](https://github.com/Vecshield/VecShield/blob/f8d9bd7a27797394522e9798425eef153ae53585/docs/library/benchmarks/asq_phi_ablation.md#L102-L140) |

Earlier benchmark artifacts move Guardian Layer to May 22, Outis to October 4 and DeidSharp to October 19. The follow-up verified two additional software archives belonging to existing projects and two additional reference-only records. The scholarly count remains six independent papers or preprints, plus the separate Zurich course report. [Dated evidence, secondary references and search coverage](audit-notes/2026-11-29-deep-search.md)

### First pass

The first pass documented **24 external reuse projects**, up from 17 on November 26. Seven projects enter the map in this check, six as evaluations and one as a software integration. All seven had documented reuse by November 26. One published a scored result after that check.

**New result since November 26.** Ahmetemintek's *Clinical PHI Protection* had saved Presidio predictions by November 24. On November 27 US Central (November 28 UTC), the project published its baseline score. It scored 1,047 of the 1,051 queries after excluding four with unresolved annotations. Strict span-and-label micro-F1 was 0.456, counting only mapped predictions. Presidio flagged 199 of the 219 PHI-free queries. [November 24 predictions](https://github.com/Ahmetemintek/clinical-phi-protection/commit/afbbcc0b9b985aba70c658dc38383543f8b58767) · [November 27 evaluation report](https://github.com/Ahmetemintek/clinical-phi-protection/blob/485ccfa81b2c2a461018f5a50d95008cffb26a69/results/presidio/evaluation_report.md)

| Earlier evidence newly added to the map | Documented use |
| --- | --- |
| August 8 · YPCC, *Agentic OntoGPT* | Tested a heuristic PII detector on 50 ASQ-PHI queries. Its exact-value F1 was 0.584. YPCC's separate [dataset directory](https://github.com/YPCC/medical-data/blob/03d46b243518f731c1245d34d607c93f265a2f6f/datasets/biomedical-nlp/named-entity-recognition.md) also recommends ASQ-PHI. [Run results](https://github.com/YPCC/agentic-ontogpt/blob/7b5d80c0fd045c7dfd372f0ca1a6d1c32a180751/benchmarking/pii/results/smoke_pii_f1.json) |
| August 28 · Terry-joop, *GLiNER evaluation* | Compared rules, a medical GLiNER model and their combination on all 1,051 queries. The results include character-level scores and how often each method flagged the 219 PHI-free queries. [Results by method](https://github.com/Terry-joop/gliner_12_evaluation/blob/d0843a7c74879d0d5b9b36380ae53138f22c16d4/results/asq_phi_external_gold.json) |
| September 21 · naxifa, *Shadow AI Governance* | Converted ASQ-PHI queries and annotations into instruction records and committed training, validation and test splits. The map counts this as an integration. [Preprocessing code and data splits](https://github.com/naxifa/Shadow-AI-Governance/commit/1144f0a935d26516dc80b2c3b080b556defbeb27) |
| October 19 · Adnana Ivana and Jiatong Li, University of Zurich | Compared Qwen3-0.6B and Presidio on all 1,051 queries. Their course report, revised November 19, cites both the *Data in Brief* article and the Mendeley dataset. [October text evaluation](https://github.com/adnana24i/PHI_Deidentification/commit/0168ec05a0f2a8201a2daa829473a2875bf28f11) · [Final report and references](https://github.com/adnana24i/PHI_Deidentification/blob/28a3d9f75c2354552c683b5028757b70df09dff6/final_report.pdf) |
| October 26 · Aurora-GOAT, *ClinDataForge* | Used ASQ-PHI as the English portion of a bilingual benchmark. The held-out test set comprised 456 ASQ-PHI queries and 176 independently generated Chinese records. The data card cites the article. [Data card](https://github.com/Aurora-GOAT/ClinDataForge/blob/f2ccd49ac128e3eb17a8d5e1dde722e6ca7108eb/docs/PHI_DATA_CARD_CN.md) · [Evaluation by language](https://github.com/Aurora-GOAT/ClinDataForge/blob/f2ccd49ac128e3eb17a8d5e1dde722e6ca7108eb/docs/PHI_METHOD_COMPARISON_CN.md) |
| November 10 UTC (November 9 US Central) · Manikandan Elumalai, *LLM gateway trust-boundary evaluation* | Tested masking on two gateway builds using all 1,051 ASQ-PHI queries and a mock downstream model. The technical report cites both article and dataset and gives recall of 53.9% and 64.6% across 2,975 scored occurrences. [Experiment E11](https://github.com/manikandan-knovant/llm-gateway-trust-boundary-eval/blob/8a72b5beb88ec1ba055d1ecf96c965954424e0cc/additions/05_additions.md#e11--independent-external-benchmark-asq-phi-both-builds-mock-0) |

**Scholarly citations.** The search found no additional journal paper, conference paper or public preprint citing the article. The six verified citing works are listed in the [November 26 review](#scholarly-citations). Five use the dataset. The Zurich course report adds a separately documented academic citation. Its project counts once among the 24 external uses. Searches covered the article and dataset DOIs, title and name variants, full-text manuscripts and public repositories. Recent works can take time to appear in citation indexes.

## November 26, 2026

**Six independent scholarly works cite the paper. Five document dataset reuse.** Two citing works have verified peer-reviewed acceptance at Machine Learning for Health (ML4H) 2026. The other four have public preprints. No proceedings publication was verified at this check. [ML4H accepted papers](https://ml4h.ahli.cc/attend/accepted-papers/)

| Change since the October 23 audit | What changed |
| --- | --- |
| Three newly identified scholarly citations | Burkin tested a de-identification toolkit on all 1,051 queries. Broyde and Joshi used 832 source queries to construct a paired benchmark. Zablon's preprint cites the article in its references. |
| Two venue and version updates | AegisVox posted v2 on November 3. Guardian Layer posted v6 on November 18. Both appear on the ML4H archival acceptance list. Each remains one citing work and one reuse project. |
| Six newly documented external reuse projects | DeidSharp, Multi-Tier Edge Triage, Health Universe, ScrubX, Health Transformation Lab NLP, and pii-sanitizer/Scrubber bring the map from 11 to **17 project families**. First discovery in this log can be later than the source date. |

### Scholarly citations

All six rows below have a verified reference to the journal article. Dates identify the initial public manuscript. Revisions and venue decisions are included in the same row.

| Work and authors | Publication status | Evidence of citation and dataset use |
| --- | --- | --- |
| *Surrogate Substitution Preserves PHI Detectability: A Multi-Detector Equivalence Study*. Qiming Bao, Sherry J. H. Feng, Kim Chester V. Eugenio, Meng Foon. | August 4, arXiv. November 18, v6. [Accepted for the ML4H 2026 archival track](https://openreview.net/forum?id=KYUHXphr9e). | Compared PHI detection before and after identifier substitution on 250 ASQ-PHI queries. Table 2 reports 77.8% replacement coverage in v6. Its paired recall endpoint covers replaced spans. The references identify the journal article. [Full text, §§4–5 and Table 2](https://arxiv.org/html/2608.03172v6) |
| *MedDeID enables locally governed clinical-text de-identification from real or synthetic training data*. Stig Hellemans, Tom Stroobants, Elyne Scheurwegs, Pieter Meysman, Philippe G. Jorens, Kris Laukens. | September 9, arXiv preprint v1. | Used all 1,051 queries as an external English benchmark. Compared character recall and over-redaction by a de-identifier trained on separate synthetic data and six comparators. [Full manuscript, Table 3 and reference 29](https://arxiv.org/pdf/2609.10049v1) · [Supplement, Table S12](https://arxiv.org/html/2609.10049v1) |
| *AegisVox: Factorized Privacy and Clinical Preservation for Long-Form Speech*. Praphul Singh, Akshat Agarwal, Ratul Ghosh, Aashna Kanuga, Devashish Khatwani, Anurag Dwarakanath, Sri Gadde, Krishnaram Kenthapadi. | October 10, arXiv. November 3, v2. [Accepted for the ML4H 2026 archival track](https://openreview.net/forum?id=DwYDkDPZbE). | Evaluated its text detector on all 1,051 queries. The paper reports results for the detector's supported label set and the full ASQ-PHI ontology. Separate corpora supplied the audio. [Independent ASQ-PHI detector evaluation, Table 5 and Weatherhead et al. reference](https://arxiv.org/html/2610.14643v2) |
| *Synthetic Clinical Data for Privacy-Preserving Research*. Allan Zablon. | November 1, Research Square preprint v1. | Citation only. The publisher's deposited reference 10 gives the article DOI. Dataset use was not established. [Preprint](https://doi.org/10.21203/rs.3.rs-11512016/v1) · [Deposited references](https://api.crossref.org/works/10.21203/rs.3.rs-11512016/v1) |
| *A local language model layered with rule-based and neural detectors for clinical text de-identification: an open-source toolkit and evaluation*. Valentin Burkin. | November 9, arXiv preprint v1. | Evaluated DeidSharp configurations and comparison tools on all 1,051 queries. The author consulted ASQ-PHI during development, so it has no held-out split. [§§3.2–3.3, Tables 1 and 3, reference 26](https://arxiv.org/html/2611.12709v1) |
| *Multi-Tier Edge Triage: Optimizing Latency for Safe Clinical Agents*. Joshua Broyde, Sarita A. Joshi. | November 20, arXiv preprint v1. The manuscript uses an ML4H Findings template. A venue acceptance was not verified. | Paired 832 original PHI-positive queries with generated length-matched PHI-free counterparts. The 1,664-query benchmark evaluates privacy screening at the query level. [§3.3, Appendix B Table 5 and Weatherhead et al. reference](https://arxiv.org/html/2611.26914v1) |

### Other external reuse added in this check

These entries document evaluation outside scholarly publications. A software reference to the article or dataset can establish attribution independently of a completed benchmark run.

| Project and credited author or maintainer | Source status and date | Documented use |
| --- | --- | --- |
| *Health Universe Ranks #1 in Clinical De-identification, Ahead of AWS, Google and Microsoft*. Health Universe. | Company benchmark report, October 2026. The publisher gives the month only. | The per-corpus table reports ASQ-PHI character recall for 12 tools, including Health Universe. The report names the dataset. No formal reference to the journal article was verified. [Report and results table](https://www.healthuniverse.com/research/deidentification-benchmark-clinical-notes) |
| *Health Transformation Lab NLP*. Health Transformation Lab, project owner John Bowyer. | Public software benchmark, October 26. | Compared de-identification engines on all 1,051 queries, reporting PHI recall and changes to clean queries. Its bibliography points to the dataset DOI. [Results](https://github.com/healthtransformationlab/health-transformation-lab-nlp/blob/main/docs/deidentification.md#results-on-asq-phi-1051-queries-external) · [Run record](https://github.com/healthtransformationlab/health-transformation-lab-nlp/commit/4d5e6a72f119fc895773d6e8e1383723ae05f5d7) |
| *pii-sanitizer / Scrubber*. Original report credited to clawdbotatg. Successor repository maintained by Austin Griffith. | Public software benchmark, October 26. Merged into Scrubber on November 16. | Ran the redaction pipeline, including its final check, on all 1,051 queries. The repository move is counted in the same family. [Dated results, §§4–5](https://github.com/clawdbotatg/pii-sanitizer/blob/96ca0e93b136075848e703e26434fed133488263/RESULTS.md) · [Successor commit](https://github.com/austintgriffith/scrubber/commit/dfc2153aae6995f4817eb3d833e92431a27ebddc) |
| *ScrubX*. Bibesh Timalsina. | Public software benchmark, October 31. | Evaluated all 1,051 queries using a normalization that strips selected titles and field words. The documentation identifies the journal article. [External evaluation](https://github.com/BibeshT-TXST/ScrubX/blob/main/eval/external/README.md) · [Dated commit](https://github.com/BibeshT-TXST/ScrubX/commit/3014ab7602b45f20de345e2dab379041edf29be4) |

### Open leads and separate author-led work

| Work and source | Evidence and counting decision |
| --- | --- |
| *Note-DeID*. sinaghadermarzi. Public software. [Literature table](https://github.com/sinaghadermarzi/note-deid/blob/main/literature.md) · [Dataset documentation](https://github.com/sinaghadermarzi/note-deid/blob/main/docs/datasets.md) | Its literature table identifies the article by PMCID. The documentation names a loader, but an implemented loader or completed ASQ-PHI run could not be verified. Excluded from scholarly citation and reuse counts. |
| *CEAP: A Cryptographic Enclave AI Pipeline for PHI-Safe Large Language Model Inference in HIPAA-Regulated Environments*. Rojan Upreti. [Author's research listing](https://www.rojanupreti.com/#research) · [Loader](https://github.com/Rojan-upreti/IEEE_Healthcom_2026/blob/main/backend/eval/asq_phi.py) | The loader supports the October integration entry. The portfolio names IEEE HealthCom. A manuscript, acceptance decision, proceedings entry, and paper reference list remain unverified. |
| *SafeSearch*. James Charl Weatherhead, Jake Craig Weatherhead, Peter A. McCaffrey. Public software. [Semantic fidelity on ASQ-PHI](https://github.com/JamesWeatherhead/SafeSearch#semantic-fidelity-on-asq-phi) | The authors used ASQ-PHI to evaluate similarity between original and reconstructed queries. Creator-led use is recorded separately from the independent project total. |

**Search scope.** The check followed the article DOI, dataset DOI, paper title, ASQ-PHI name variants and project names through public citation indexes, full text, venue decisions and implementation records. The article had one indexed citation in [Crossref](https://api.crossref.org/works/10.1016/j.dib.2026.112586), four in [Semantic Scholar](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1016/j.dib.2026.112586/citations?fields=title), and five in [OpenAlex](https://api.openalex.org/works?filter=cites:W7128588181). The indexes overlap and each misses at least one verified work. The tally counts unique works whose own references or publisher-deposited metadata identify the article. Repository mentions, forks, mirrors and preprint revisions do not add scholarly citations. Results describe the authors' documented use. Scores were not independently rerun.

## October 23, 2026 baseline

The [October audit](https://github.com/JamesWeatherhead/asq-phi-in-the-wild/tree/5d4883081042a9a787bf008e6feefbe08f09a26e/audit-notes) documented **11 independent reuse projects**. Three were the Guardian Layer, MedDeID and AegisVox papers listed above. The other eight were the following public artifacts. The October scholarly endpoint was empirical use, so the November comparison reports newly identified works rather than change in an index's “cited by” counter.

| Work and credited owner | Public artifact | What the October audit verified |
| --- | --- | --- |
| HANK Safe Harbor. Hank AI. | [Model card](https://huggingface.co/hank-ai/hank-safe-harbor) | Evaluated a two-encoder detection and replacement pipeline on all 1,051 queries. |
| Outis. Eric Hauser. | [Software benchmark](https://github.com/ewhauser/outis/blob/main/benchmarks/README.md) | Compared three de-identifiers on 1,051 queries. The team inspected failures during development. |
| Pype-Deid. mlei06. | [Software documentation](https://github.com/mlei06/Pype-Deid/blob/main/docs/data-ingestion.md) | Implemented an ASQ-PHI parser and command-line export to JSONL and BRAT. |
| Inkguard. Alize Wajahat / inkguard-app. | [Software evaluation](https://github.com/inkguard-app/inkguard/blob/main/benchmark/RESULTS.md) | Used separate halves of ASQ-PHI for tuning and testing. |
| Korean Step 4 PII candidate dataset. bbanany. | [Dataset card](https://huggingface.co/datasets/bbanany/step4_sllm_v2) | Adapted ASQ-PHI's variation in writing styles to generate Korean examples. Use of original query records was not established. |
| Browser-local clinical de-identification. aaronge-2020. | [Software evaluation](https://github.com/aaronge-2020/prerounding-checklist/blob/main/docs/deidentification/DATA.md) | Evaluated a browser-local NER and rules pipeline on all 1,051 queries. |
| CEAP. Rojan Upreti. | [Software integration](https://github.com/Rojan-upreti/IEEE_Healthcom_2026/blob/main/backend/eval/asq_phi.py) | Implemented a public-corpus loader that maps ASQ-PHI annotations to spans. |
| Validation and Benchmarks. Protostar AI, LLC. | [Vendor report](https://protostarai.com/validation.html) | Reported clinical detector metrics on ASQ-PHI. |

Two named mentions were outside the October reuse count. YPCC's [Clinical GLiNER KG data policy](https://github.com/YPCC/clinical-gliner-kg/blob/main/docs/data-policy.md) lists ASQ-PHI as an extra dataset. KlusAI's [EuroPriv-Bench prior-art table](https://github.com/klusai/europriv-bench/blob/main/docs/prior-art.md) lists it as related work.
