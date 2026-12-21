# Velox Foods – LLM-Powered Aspect-Based Sentiment Analysis

An LLM-powered customer review analysis project exploring how restaurant feedback can be transformed into actionable business insights. The project compares local inference with Ollama against cloud inference through the Groq API, with a focus on processing speed, output coverage, and estimated cost.

> **Project status:** Experimental comparison / pilot recommendation. The current evaluation does not yet establish which model is more accurate at the individual aspect level.

## Business Context

Velox Foods wants to better understand the factors shaping customer experience and investigate why franchise growth may be stagnating. Customer reviews can reveal recurring strengths and pain points that may not be visible in high-level business metrics.

This project explores sentiment analysis across four customer-experience dimensions:

- **Food Quality**
- **Service**
- **Value**
- **Ambiance**

The intended business outcome is to help identify which parts of the restaurant experience may need attention. The accompanying evaluation report notes an important limitation: the reported results are currently overall-score results, not a complete evaluation for each of the four aspects.

## Project Objectives

1. Explore an LLM-based workflow for extracting sentiment from restaurant reviews.
2. Compare local and cloud LLM inference in terms of processing time and output coverage.
3. Estimate the potential cost of processing a larger review backlog through a cloud API.
4. Assess whether cloud inference is a practical option for a controlled pilot.
5. Identify evaluation and data-quality checks needed before production use.

## Approach

The repository contains a `data/` directory, a `notebook/` directory, and an `environment.yml` file for the project environment.

The documented comparison includes:

| Setup | Model / service described in the report | Execution |
|---|---|---|
| Local | Llama 3.2 through Ollama | Internal/local hardware; no API usage fee |
| Cloud | Llama 3.3 through Groq API | Cloud inference; usage-based API cost |

**Model-name note:** The comparison table in the report also labels cloud runs as `gpt-oss-120b` and `gpt-oss-20b`. The report therefore contains inconsistent model naming between its objective section and comparison table. Confirm the exact model identifiers against the notebooks before treating these labels as definitive.

## Results: Local vs Cloud Processing

The accompanying analysis report provides the following benchmark figures:

| Measure | Local: Ollama | Cloud: Groq (`gpt-oss-120b`) | Cloud: Groq (`gpt-oss-20b`) |
|---|---:|---:|---:|
| Missing durations | 2 of 50 (4%)* | 0 of 50 (0%) | 2 of 50 (4%) |
| Projected time for 50,000 reviews | 222.7 hours (~9.3 days) | 15.2 hours | 16.5 hours |
| Overall-score coverage | 42 of 52 (80.77%) | 52 of 52 (100%) | 50 of 52 (96.15%) |
| Estimated full-backlog API cost | No API fee; electricity and machine time still have a cost | $26.42 | $14.04 |

\*The report notes that an earlier notebook calculation gives a different missing-duration figure (10%). This should be reconciled before using the benchmark as a final performance result.

### What the results suggest

- The Groq cloud runs are substantially faster than the local Ollama run in this test.
- The report's time-per-review boxplot shows Groq with a much shorter and more consistent processing time. Based on the medians, Ollama takes approximately **14 times longer per review**.
- Groq returned an overall score for more rows in the merged test data than Ollama.
- These results support testing cloud inference for throughput; they do **not** prove that the cloud model is more accurate.

## Cost Assumptions

The report's operational estimate uses the following token-price assumptions:

- Input: **$0.33 per million tokens**
- Output: **$0.71 per million tokens**

The resulting $26.42 and $14.04 estimates are modelled estimates based on those assumptions, not verified current API quotations. Check current provider pricing and actual token usage before making a deployment decision.

## Evaluation and Data-Quality Caveats

The report identifies several limitations that should be addressed before scaling:

1. **Different row counts:** the original review data contains 50 reviews, while the merged accuracy data contains 52 rows.
2. **Potential duplicates:** clean the merged dataset and check for duplicated records before calculating coverage or comparing model outputs.
3. **Incomplete aspect-level evaluation:** although Food Quality, Service, Value, and Ambiance are the intended analysis dimensions, the current report presents overall-score results rather than a complete evaluation for each aspect.
4. **Accuracy is not established:** the available comparison does not provide enough evidence to conclude that one model is more accurate.
5. **Prediction errors:** the error boxplot indicates that many errors fall around 0.5–0.75 absolute error, with a small number of larger-error outliers.
6. **Benchmark consistency:** reconcile the missing-duration figures and confirm the exact cloud model identifiers in the notebooks.

## Recommendation

The report recommends a **small, human-reviewed pilot using Groq (`gpt-oss-120b`)**, rather than immediately processing the complete review database.

Before expanding the pilot:

- Verify current API pricing and calculate costs using observed token consumption.
- Clean the input and merged datasets, including duplicate checks.
- Reconcile row counts and missing-duration calculations.
- Evaluate sentiment quality separately for Food Quality, Service, Value, and Ambiance using a reviewed reference sample.
- Route uncertain or high-impact feedback for human review.

The current evidence makes a case for cloud processing speed, not for automatic full-scale deployment or superior sentiment accuracy.

## Repository Structure

```text
Velox-Foods-LLM-Aspect-Based-Sentiment-Analysis/
├── data/                 # Project data
├── notebook/             # Analysis and model-comparison notebooks
├── environment.yml       # Environment dependencies
├── Velox Foods_Review_Analysis.docx
├── LICENSE
└── README.md
```

## Getting Started

The repository includes an `environment.yml` file. Create the Conda environment from the repository root:

```bash
conda env create -f environment.yml
conda activate <environment-name>
```

Then start Jupyter:

```bash
jupyter notebook
```

Open the relevant notebook from the `notebook/` directory.

> The environment name and exact notebook execution order are not specified in the accompanying report. Check `environment.yml` and the notebook files for the exact values and any required credentials or local services.

## Tools and Technologies

Technologies explicitly identified in the project report and repository description:

- **Python / Jupyter Notebook** – analysis workflow
- **Ollama** – local LLM inference
- **Llama 3.2** – local model named in the report
- **Groq API** – cloud LLM inference
- **Llama 3.3** – cloud model named in the report's objective section
- **Conda** – environment management

The report's comparison table separately names Groq `gpt-oss-120b` and `gpt-oss-20b`; verify the actual notebook configuration before finalising model references.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
