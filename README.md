# SUD — Brain Data Capstone

**English (default)** | [한국어](README.ko.md)

Research plan v0.2 · 2026-12-21 · Planning only: no dataset download, model training or experimental results yet.

## Research question

**How do split design, signal representation and channel selection affect alcohol-related EEG classification on unseen participants?**

Working title: *Beyond Accuracy: Evaluating Generalization in Alcohol-Related EEG Classification*.

Build a reproducible public-data study, compare transparent ML with one compact DL model, then explain findings through a bilingual research explorer. Education becomes an output of research.

## Dataset shortlist

| Priority | Dataset | Why consider it | Selection gate |
| --- | --- | --- | --- |
| Start | [UCI EEG Database](https://archive.ics.uci.edu/dataset/121/eeg+database) | Alcohol-related EEG; 122 participants, 64 electrodes, 256 Hz; CC BY 4.0 | Verify actual usable subjects, conditions and error trials; provided large-set train/test reuse participants |
| Extension | [OpenNeuro ds005907](https://openneuro.org/datasets/ds005907), [canonical README](https://github.com/OpenNeuroDatasets/ds005907) | 53 community participants; alcohol/beverage cues and a three-armed-bandit task | Inspect event dictionary, alcohol variables, group definitions, license and file access; hazardous drinking is not a clinical SUD diagnosis |
| Advanced alternative | [SUDMEX CONN / ds003346](https://openneuro.org/datasets/ds003346), [dataset paper](https://www.nature.com/articles/s41597-022-01251-3), [author repository](https://github.com/neuropsytox/SUDMEX_CONN) | Paper reports 74 CUD participants and 64 controls; structural, diffusion and resting-state MRI plus clinical/cognitive data | Higher preprocessing burden; verify release, QC exclusions, confounds and data license separately from code license |

### Kaggle access candidates

- [EEG-Alcohol](https://www.kaggle.com/datasets/nnair25/Alcoholics)
- [CSV version](https://www.kaggle.com/datasets/yahamid/eeg-alcohol-normal-combined)
- [Spectrogram images](https://www.kaggle.com/datasets/sayeemmohammed/eeg-spectrogram-images)

These pages exist; file inventories, licenses and participant mapping were not verified in this review. Prefer original UCI files. A mirror is usable only if subject IDs and transformation provenance survive. Mirrors of the same cohort are not external validation data.

### Roboflow assessment

The reviewed [Drug Addiction project](https://universe.roboflow.com/new-srfiv/drug-addiction) contains 80 images with face-feature labels, not brain signals or established SUD outcomes. Exclude it. No suitable brain-SUD dataset was verified on Roboflow in this search.

## First experiment

Start with UCI only and one task condition. Use subject IDs solely for grouping; remove label-encoding IDs and filenames from predictors.

1. Build a versioned manifest: subject, trial, condition, label, quality status and exclusion reason. Count subjects, trials and derived windows separately.
2. Inspect epoch timing and length before choosing features. One-second recordings limit frequency resolution. Predeclare a small set of justified band-power/ERP summaries.
3. Establish majority-class and standardized logistic-regression baselines using grouped validation.
4. Compare one compact 1D CNN or EEG-oriented model. Spectrogram CNN is optional after validating subject provenance and time-frequency settings.
5. Compare participant-level versus trial-level splitting, full versus predeclared reduced channels, and ML versus DL. Do not pre-judge the outcome.

## Evaluation rules

Freeze an untouched participant test group before tuning. Use grouped inner validation, keeping all trials, windows and augmentations of one person together. Fit scaling, selection, resampling and learned preprocessing only on training folds.

Report balanced accuracy, macro-F1, ROC-AUC where defined, confusion matrix, sensitivity/specificity, exclusions and group counts. Predeclare trial-to-subject aggregation and report participant-level metrics. Resample participants for uncertainty estimates. Match eligible cohorts and tuning budgets across models.

Trial-random splitting is a labeled within-cohort comparison, not a claim about new people. Check demographic, task and recording-quality confounds when metadata permit. Case-control labels do not establish causation, future addiction, relapse or validity in adolescents.

## 24-week proposal

| Weeks | Work | Deliverable |
| --- | --- | --- |
| 1–2 | Small sample, parsing and license/provenance audit | Data card and feasible question |
| 3–5 | QC, EDA, exclusions and frozen subject splits | Manifest and preprocessing specification |
| 6–9 | Reproducible classical baseline | Notebook, metrics and error review |
| 10–13 | One compact DL model and planned comparisons | Configuration and training logs |
| 14–17 | Channel/representation comparisons and uncertainty | Figures and limitations memo |
| 18–21 | Bilingual research explorer using precomputed examples | Cohort, signal, split and error views |
| 22–24 | Report, English abstract, presentation and handover | Reproducibility package and contribution log |

Advance after each deliverable works. Reject mirrors lacking usable subject mapping. Narrow or change the question before scaling computation when data cannot support it.

## Service, evidence and data management

The proposed service is a research dashboard with English default and Korean selection. Define an audience and task before usability testing. Do not offer individual diagnosis or upload classmates' health records.

Record actual hours, decisions, code contributions, failed experiments, feedback and revisions. Admissions claims must follow evidence; do not invent novelty, reach or clinical benefit.

Add data cards, notebooks, code and reports when work exists. Keep raw/derived brain data outside Git unless redistribution is explicitly justified. Save source URLs, versions, checksums, manifests, seeds, configurations, runtimes and package versions. Do not publish private planning-document URLs or personal records.

## Language and update policy

README.md is English by default; README.ko.md provides the matching Korean version. Both must expose language links and consistent research status. Future interfaces use English default with a Korean switch. Google Docs uses English and 한국어 tabs; Legacy preserves the original presentation.

## Change log

- 2026-12-21 v0.2: shifted from education-first planning to a dataset-based CP; added candidate sources, evaluation design and bilingual documentation.
- 2026-12-21 v0.1: initial education plan, retained in Git history and the planning document.
