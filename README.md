<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:0B1020,22:16325B,48:24527A,73:2F74C0,100:69B3FF&text=Semantic%20Drift%20in%20Code-Switched%20Context&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=Multilingual%20AI%20Data%20Pipeline%20%7C%20Code-Switched%20NLP%20%7C%20Model-Ready%20Dataset%20Preparation&descSize=17&descAlignY=60&animation=fadeIn" alt="Semantic Drift banner" />

Turning noisy multilingual text into clean, structured, model-ready data for AI/ML workflows



Data Engineering · Multilingual AI · Preprocessing · Label Alignment · Training Data Preparation · Reproducible Pipelines

</div>

🧠 What this project is

Semantic Drift in Code-Switched Context is a master’s-level AI/NLP data pipeline project focused on preparing multilingual, code-switched datasets for downstream machine-learning workflows.

Instead of presenting this as “just an NLP notebook,” the repository is best understood as a model-enablement layer for AI systems that operate on noisy mixed-language text.

It supports multiple language understanding tasks and transforms raw corpus files into clean, structured, ML-ready datasets.

<div align="center">

Raw Code-Switched Data → Cleaning & Normalization → Token/Label Preservation → Processed Outputs → AI/ML Training Pipelines

</div>

🚀 Why this is valuable in AI / ML

<table>
<tr>
<td width="33%" valign="top" align="center">

🌍 Multilingual AI

Works with code-switched language pairs, a realistic challenge in modern conversational AI, social media NLP, and multilingual model evaluation.

</td>

<td width="33%" valign="top" align="center">

🧹 Data Quality Layer

Builds the preprocessing backbone required before training or evaluating models for token classification and sequence-level tasks.

</td>

<td width="33%" valign="top" align="center">

⚙️ Reproducible Pipeline

Provides a configurable CLI-driven workflow so dataset preparation is repeatable across tasks, languages, and data splits.

</td>
</tr>
</table>

✨ Supported AI tasks

This repository is structured to prepare datasets for several core language-AI tasks:

Task

Description

LID

Language Identification

NER

Named Entity Recognition

POS

Part-of-Speech Tagging

SA

Sentiment Analysis

Supported language combinations

Hindi–English (hineng)

MSA–Egyptian Arabic (msaea)

Nepali–English (nepeng)

Spanish–English (spaeng)

This makes the project relevant to multilingual NLP, robust model training, and language-mixing analysis.

🔬 Core pipeline capabilities

1) Dataset loading

The pipeline dynamically selects a dataset split using:

task

language pair

variant (train, validation, test)

2) Text normalization

The preprocessing layer cleans noisy social / user-generated text by handling:

Unicode normalization (NFKC)

lowercasing

whitespace normalization

URL removal

HTML tag removal

mention removal

hashtag removal

emoji stripping

3) Token-label integrity

For token-level datasets, the pipeline preserves alignment between:

words

language IDs

named-entity labels

This is one of the most important parts of preparing reliable training data.

4) Processed output generation

Cleaned outputs are written into:

data/processed/

so they can be consumed by downstream ML experiments.

🏗️ AI / ML system view

              ┌─────────────────────────────┐
              │ Raw code-switched datasets  │
              └──────────────┬──────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │ Config-driven selection  │
                │ task + lang + split      │
                └──────────────┬───────────┘
                               │
                               ▼
                ┌──────────────────────────┐
                │ Text preprocessing       │
                │ normalization / cleanup  │
                └──────────────┬───────────┘
                               │
                               ▼
                ┌──────────────────────────┐
                │ Token-label preservation │
                │ words / lid / ner        │
                └──────────────┬───────────┘
                               │
                               ▼
                ┌──────────────────────────┐
                │ Processed structured     │
                │ AI/ML-ready datasets     │
                └──────────────┬───────────┘
                               │
                               ▼
                ┌──────────────────────────┐
                │ Training / evaluation /  │
                │ robustness experiments   │
                └──────────────────────────┘

📌 What makes it feel industry-relevant

<table>
<tr>
<td width="50%" valign="top">

✅ Already demonstrated

modular project structure

reusable dataset preparation functions

CLI-based execution

configurable preprocessing

processed data output pipeline

multilingual task support

token-level cleaning logic

</td>

<td width="50%" valign="top">

🔭 Strong production relevance

training-data preparation for AI systems

preprocessing for multilingual assistants

foundation for evaluation pipelines

support layer for model robustness studies

reusable input stage for MLOps / experimentation workflows

</td>
</tr>
</table>

📂 Repository structure

Semantic-Drift-in-Code-Switched-Context/
│
├── configs/
│   ├── data.yaml
│   └── preprocess.yaml
│
├── scripts/
│   └── execute.py
│
├── src/
│   └── data_preparation/
│       ├── load_data.py
│       ├── preprocess_data.py
│       └── prepare_data.py
│
├── data/
│   └── processed/
│
└── requirements.txt

🛠️ Tech stack

Layer

Tools / Libraries

Language

Python

Data Processing

Pandas

Configuration

YAML

Pipeline Execution

argparse CLI

Text Cleaning

regex + Unicode normalization

Output Format

CSV

Project Style

modular, script-driven, reproducible

▶️ How to run

Install dependencies

pip install -r requirements.txt

Execute the pipeline

python scripts/execute.py --task lid --lang hineng --variant train --file_format csv

Accepted arguments

--task     = lid | ner | pos | sa
--lang     = hineng | msaea | nepeng | spaeng
--variant  = train | validation | test
--file_format = csv

🎯 Best way to present this project

This repository is strongest when framed as:

A multilingual AI data-preparation pipeline for code-switched text, built to support model training, evaluation, and robustness studies across multiple language understanding tasks.

That positioning makes it relevant for:

AI / ML Engineer

NLP Engineer

Data Engineer (ML data pipelines)

Applied Scientist

Research Engineer

MLOps / data-centric AI workflows

🔭 Natural next upgrades

If you continue developing it, strong next steps would be:

add model training baselines for each task

integrate embeddings / transformer fine-tuning

add experiment tracking

include evaluation metrics dashboards

package as a reusable preprocessing module

add tests and data validation checks

connect it to a training pipeline for multilingual transformers

<div align="center">

From language mixing → to clean structure → to model-ready intelligence

A data-centric AI project focused on multilingual robustness, preprocessing quality, and downstream ML readiness.

</div>
