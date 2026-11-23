# Discovering Fall Injury Patterns in Medical Narratives

**Project status:** The NEISS-based exploratory pipeline and local Streamlit Explorer have been implemented. The instructor has granted permission to use CPSC NEISS in place of the originally allocated DrivenData source. Independent human screening and cluster-coherence reviews are still required before the themes or screening accuracy can be called validated.

> **Scope warning:** the 201,627 records analysed here are older-adult NEISS injury records retained by a broad fall-keyword screen. They are **fall candidates, not confirmed falls**. Cluster shares describe this keyword-candidate frame only; they are not the prevalence or distribution of all older-adult falls.

**Latest implementation:** [fast-track/submission-ready](https://github.com/yashrajsharma0/discovering-fall-injury-patterns/tree/fast-track/submission-ready). The branch contains the current pipeline, source code, dashboard and technical documentation.

## Project objectives

The project allocation asks us to:

1. Build a discovery system that clusters narratives into recurring circumstance patterns and quantifies each.
2. Produce a clustering of narratives with named themes and their share of incidents.
3. Report silhouette, cluster stability and human-rated theme coherence.

The required baseline is keyword-frequency counting, and the required application deliverable is an Explorer dashboard with theme drill-down.

## Data source and download

The working dataset is prepared from **U.S. Consumer Product Safety Commission (CPSC) National Electronic Injury Surveillance System (NEISS) public-use annual data for treatment years 2019–2022**.

**Official CPSC links:**

- [CPSC — National Electronic Injury Surveillance System (NEISS)](https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data) — overview, archived annual data and data dictionary.
- [CPSC — NEISS online query and archived annual downloads](https://www.cpsc.gov/cgibin/NEISSQuery/Home.aspx) — choose the *Archived Annual NEISS Data* section, then select each year (2019, 2020, 2021 and 2022) and a file format such as tab-delimited text.
- [CPSC — NEISS Frequently Asked Questions](https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data/Neiss-Frequently-Asked-Questions) — explains the sampling system, narrative fields and data scope.
- [Original project allocation — DrivenData](https://www.drivendata.org/competitions/217/cdc-fall-narratives/) — retained here as the originally allocated source, not the dataset used for the current analysis.

CPSC describes NEISS as a probability sample of U.S. hospital emergency departments used to estimate consumer-product-related injuries. The public CPSC NEISS download is **not** the complete CDC NEISS All Injury Program dataset. Each archived annual file contains a calendar year of cases and brief incident narratives; CPSC provides the annual files in Excel, tab-delimited text and SAS formats. The 2019 data structure includes the expanded narrative field introduced for treatment dates beginning January 1, 2019.

### How this project defines its analysis frame

The prepared local extract applies these steps:

1. Combine the CPSC NEISS annual files for 2019–2022.
2. Restrict to records with age **65 years or older**.
3. Apply a broad fall-related keyword screen to retain candidate narratives for analysis.

| Treatment year | Age-65+ NEISS records | Keyword-screened candidates |
|---:|---:|---:|
| 2019 | 65,977 | 50,672 |
| 2020 | 60,343 | 47,502 |
| 2021 | 66,769 | 52,440 |
| 2022 | 64,156 | 51,013 |
| **Total** | **257,245** | **201,627** |

The 78.38% candidate-screen share is a property of the broad keyword rule, **not** a measured fall rate, screening precision or fall prevalence. The keyword screen can retain false positives and miss falls described without the selected terms.

The prepared file expected by the scripts is:

**data/neiss_2019_2022_fall_candidates.csv**

**The prepared candidate CSV and annual raw data are not stored in this public repository.** Download the annual public-use data from CPSC and keep the prepared extract locally. The project scripts documented below expect the prepared candidate CSV; this repository does not currently provide a single automated raw-download-to-prepared-extract command.

## Method

The current full-candidate exploratory pipeline is:

1. **DX-aware event-text extraction (parser V3):** retain the narrative text before the first recognized diagnosis (DX) boundary; preserve the original narrative; flag multiple, leading and suspicious unparsed diagnosis markers. This is a heuristic text parser, not a clinical NLP system.
2. **Text cleaning:** normalize text while preserving medically and contextually relevant words.
3. **Negation-preserving domain TF–IDF:** word unigrams and bigrams; min_df=3, max_df=0.95, up to 30,000 features and sublinear term frequency. Common reporting/demographic boilerplate is removed while negation terms such as no, not and without are retained.
4. **LSA:** TruncatedSVD to 100 dimensions, followed by L2 normalization.
5. **Clustering:** K-Means with K=8, random seed 42 and 10 initializations for the full-frame run.

K=8 is the **provisional candidate for human review**, not a proven optimum or clinically validated theme solution. Cluster IDs are arbitrary. Top model terms and AI-drafted theme hypotheses are review aids, not human-approved theme names.

## Latest full-candidate results

The full-frame run was completed on all 201,627 keyword-screened candidates.

| Metric | Result |
|---|---:|
| Candidate narratives clustered | 201,627 |
| Number of clusters | 8 |
| Sampled silhouette | **0.06145** |
| Silhouette space | Euclidean distance in 100D L2-normalized LSA |
| Silhouette sample | Up to 5,000 records |
| Largest cluster | 71,080 records (35.253%) |
| Smallest cluster | 10,067 records (4.993%) |
| Sum of SVD explained-variance ratios | 0.26828 |

A silhouette of 0.06145 indicates **weak cluster separation**. It is reported as calculated; it should not be described as a high-accuracy result.

### Cluster counts and candidate-frame shares

| Cluster ID | Records | Raw share of candidates | NEISS-weighted point estimate | Weighted share within candidate frame |
|---:|---:|---:|---:|---:|
| 0 | 71,080 | 35.253% | 3,338,739.05 | 35.689% |
| 1 | 17,598 | 8.728% | 774,014.39 | 8.274% |
| 2 | 20,099 | 9.968% | 954,116.52 | 10.199% |
| 3 | 16,770 | 8.317% | 801,092.93 | 8.563% |
| 4 | 10,067 | 4.993% | 469,797.42 | 5.022% |
| 5 | 33,214 | 16.473% | 1,603,966.95 | 17.146% |
| 6 | 13,449 | 6.670% | 575,126.46 | 6.148% |
| 7 | 19,350 | 9.597% | 838,165.56 | 8.960% |

The weighted values are **point estimates within the keyword-candidate frame**, calculated by summing the NEISS case weights for candidate records. They are not counts of all older-adult falls. The prepared candidate extract contains Weight but omits Stratum and PSU; therefore this project does **not** report design-based standard errors or 95% confidence intervals.

## Controlled benchmark and stability results

A separate set of deterministic samples was drawn by treatment year (seed 42): 1,250 records per year for the 5k benchmark and 2,500 per year for the 10k benchmark. The following are the event-text LSA results:

| Sample | K | Sampled silhouette | Largest cluster | Mean pairwise holdout ARI |
|---|---:|---:|---:|---:|
| 5,000 | 8 | 0.06553 | 34.86% | **0.8205** |
| 5,000 | 10 | 0.07094 | 28.68% | 0.6647 |
| 10,000 | 8 | 0.06345 | 34.84% | **0.7759** |
| 10,000 | 10 | 0.07201 | 28.86% | 0.6391 |

Holdout stability uses five refits and the same untouched holdout for each comparison (10 pairwise ARI comparisons). ARI measures assignment repeatability, **not** semantic correctness. K=10 has a higher silhouette within the same LSA feature space but lower holdout repeatability than K=8 in both samples. K=8 is therefore the provisional review candidate; independent human coherence review is still the deciding check.

Silhouette scores from TF–IDF cosine space and normalized-LSA Euclidean space are not directly comparable.

### HDBSCAN alternative

HDBSCAN was also tested on the 5k normalized-LSA sample. At the tested settings it labelled 57.28%–83.70% of records as noise, so it was not selected as the primary clustering method.

## Human validation and current limitations

The following validation work is prepared but must be completed by people:

- **Fall-screen review:** two independent blinded reviewers are to label a stratified 160-record sample (candidate and non-candidate cases from each year) as yes, no or uncertain. Disagreements require human adjudication. Screening precision/recall is not available until that process is complete.
- **Theme-coherence review:** two reviewers are to independently inspect 10 examples from each of the eight full-frame clusters, assign human theme names and rate coherence from 1–5. Final named themes and human-rated coherence results are not yet available.

AI-assisted suggestions are not ground truth. The earlier 20-case sequential pilot is not a representative accuracy estimate. Do not report screening accuracy or final human coherence until the independent review and adjudication are finished.

## Run locally (Windows PowerShell)

Use Python 3.10 or 3.11. From the project root:

    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python -m pip install -r .\requirements.txt

Place the prepared candidate CSV at data\neiss_2019_2022_fall_candidates.csv. Run the controlled benchmarks:

    python .\src\run_discovery_benchmark.py --input .\data\neiss_2019_2022_fall_candidates.csv --output-dir .\results\benchmark_5000_final --per-year 1250 --seed 42 --silhouette-sample 2000 --k-values 4 6 8 10

    python .\src\run_discovery_benchmark.py --input .\data\neiss_2019_2022_fall_candidates.csv --output-dir .\results\benchmark_10000_final --per-year 2500 --seed 42 --silhouette-sample 2000 --k-values 6 8 10

Run the full-candidate K=8 experiment in a new output directory:

    python .\src\run_full_candidate_lsa.py --input .\data\neiss_2019_2022_fall_candidates.csv --output-dir .\results\full_candidate_event_lsa_k8 --clusters 8 --seed 42

Launch the local Explorer:

    python -m streamlit run .\app\streamlit_app_neiss_weighted.py

The dashboard reads local assignment/metric files from results/ and joins the full-frame cluster index to the local candidate CSV for narrative drill-down. It does not upload data to a hosted service. The Windows dashboard was launched locally and the full 201,627-candidate view was displayed during the team's demo check.

## Repository contents and privacy

The current implementation is in [fast-track/submission-ready](https://github.com/yashrajsharma0/discovering-fall-injury-patterns/tree/fast-track/submission-ready), including:

- src/ — parser, benchmark, clustering, stability, screening-review and validation scripts.
- app/streamlit_app_neiss_weighted.py — local NEISS-weighted Explorer.
- docs/PROJECT_AUDIT_AND_RESULTS.md — detailed audit, benchmark results, full-frame metrics and limitations.
- docs/CA1_SUBMISSION_CHECKLIST.md — remaining submission gates.
- README_CA1_IMPROVEMENTS.md and CA1_HANDOFF_START_HERE.md — technical handoff guidance.

The repository intentionally excludes the raw/processed datasets, results/ experiment outputs, case-level reviewer CSVs and internal analysis keys. Keep these local and private. Do not use git add -f to bypass .gitignore.

## Remaining work

1. Complete both independent fall-screen reviews and adjudicate disagreements; calculate screening metrics only from verified human labels.
2. Complete both independent K=8 theme-coherence reviews; then agree final theme names and coherence scores.
3. Keep report and presentation placeholders, group metadata, contribution statements and signatures accurate and complete.
4. If design-based confidence intervals are required, recover the correct NEISS Stratum and PSU variables from the annual source files and use an appropriate survey-design variance method.
5. Rehearse the local dashboard demonstration and verify it reads the exact data/results folder used for the presentation.

## AI-tool disclosure

AI assistance was used for planning, code scaffolding, debugging support and documentation. The team must review, understand, test and disclose the assistance actually used, in accordance with course requirements.
