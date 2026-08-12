<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=transparent&height=270&color=gradient&customColorList=12,19,24,30&text=SEMANTIC%20DRIFT&fontColor=8FD3FF&fontSize=66&fontAlignY=34&desc=CODE-SWITCHED%20AI%20%E2%80%A2%20MULTILINGUAL%20DATA%20PIPELINES%20%E2%80%A2%20MODEL%20ROBUSTNESS&descSize=18&descAlignY=56&animation=twinkling" alt="Semantic Drift banner" />

🌐 Multilingual AI infrastructure for transforming noisy code-switched language into reliable, model-ready data

<p>
<img src="https://img.shields.io/badge/4-AI%20Tasks-6C63FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/4-Language%20Pairs-00B8D9?style=for-the-badge" />
<img src="https://img.shields.io/badge/3-Data%20Splits-00A67E?style=for-the-badge" />
<img src="https://img.shields.io/badge/CLI-Reproducible-F59E0B?style=for-the-badge" />
</p>



Multilingual AI · Data-Centric ML · Code-Switching · Training Data Engineering · Label Alignment · Robustness Research

</div>

<table>
<tr>
<td width="56%" valign="top">

🚀 Why this project matters

Modern AI systems rarely receive perfectly clean language.

Real users mix languages, use slang, mention handles, paste URLs, add emojis, and switch context mid-sentence.

Semantic Drift in Code-Switched Context builds the data preparation and experiment-enablement layer needed before multilingual models can be trained, evaluated, or stress-tested reliably.

Instead of treating this as only an NLP preprocessing project, the repository is structured as a reusable AI/ML data pipeline for multilingual model workflows.

</td>

<td width="44%" valign="top">

⚡ In one line

NOISY MULTILINGUAL TEXT
        ↓
CLEAN + ALIGN
        ↓
STRUCTURED DATA
        ↓
MODEL-READY INPUTS

🎯 Primary value

Reliable inputs for multilingual AI experiments

</td>
</tr>
</table>

🧠 The AI/ML lens

<table>
<tr>
<td width="25%" align="center">

🌍 Multilingual

Code-switched language pairs across English, Hindi, Spanish, Nepali, Arabic.

</td>
<td width="25%" align="center">

🧹 Data-Centric

Focuses on data quality before training, where many ML failures originate.

</td>
<td width="25%" align="center">

🧬 Label-Safe

Preserves token ↔ label relationships during cleaning.

</td>
<td width="25%" align="center">

⚙️ Reproducible

Runs through a CLI using task, language, split, and output controls.

</td>
</tr>
</table>

🌐 Multilingual task matrix

<div align="center">

AI Task

Hindi–English

MSA–Egyptian Arabic

Nepali–English

Spanish–English

Language Identification

✅

✅

✅

✅

Named Entity Recognition

✅

✅

—

✅

POS Tagging

✅

—

—

✅

Sentiment Analysis

—

—

—

✅

</div>

Supported task families

<div align="center">

LID → language understandingNER → entity extractionPOS → syntactic modelingSA → sequence-level sentiment

</div>

🔬 Pipeline architecture

┌───────────────────────────────────────────────────────────────┐
│                      RAW DATA REGISTRY                        │
│ task × language × train/validation/test                      │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│                       DATA LOADER                             │
│ dynamic file selection + dataframe ingestion                 │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│                    TEXT NORMALIZATION                         │
│ Unicode • URLs • HTML • mentions • hashtags • emojis         │
│ whitespace normalization • lowercase                         │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│                    LABEL ALIGNMENT                            │
│ preserve words ↔ language IDs ↔ entity labels                │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│                   PROCESSED DATA OUTPUT                       │
│ clean CSV datasets ready for downstream model workflows      │
└───────────────────────────────────────────────────────────────┘

🧹 What the preprocessing layer handles

<table>
<tr>
<td width="33%" valign="top">

📝 Normalize

Unicode NFKC

lowercase text

strip whitespace

collapse repeated spaces

</td>

<td width="33%" valign="top">

🧽 Remove noise

URLs

HTML tags

mentions

hashtags

emojis

</td>

<td width="33%" valign="top">

🧬 Preserve structure

word tokens

language IDs

NER labels

token-level ordering

</td>
</tr>
</table>

Key engineering detail: empty tokens created during cleaning are removed together with their aligned labels, reducing the risk of corrupting token-level supervision.

⚙️ Config-driven experimentation

The project separates dataset selection from preprocessing behavior.

configs/data.yaml

Defines the dataset registry across:

task
language pair
train / validation / test

configs/preprocess.yaml

Defines preprocessing intent such as:

unicode normalization
lowercasing
empty-value filtering
output format

This structure makes the pipeline easier to extend without rewriting execution logic.

💻 CLI-first workflow

python scripts/execute.py \
  --task lid \
  --lang hineng \
  --variant train \
  --file_format csv

Example output

data/processed/lid_hineng_train.csv

The checked-in processed Hindi–English LID sample contains 4,823 training rows, giving the repository a concrete end-to-end pipeline artifact.

🧭 Why this is more than "just NLP"

<div align="center">

Traditional NLP framing

AI/ML systems framing

clean text

build reliable model inputs

remove noise

reduce training/evaluation contamination

process labels

protect supervision integrity

support language tasks

enable multi-task ML experiments

scripts

reproducible data pipeline

multilingual text

robustness under real-world language mixing

</div>

That makes the project relevant to:

AI Engineer · ML Engineer · Research Engineer · Applied Scientist · NLP Engineer · Data-Centric AI / ML Platform roles

📂 Clean project architecture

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
│       └── lid_hineng_train.csv
│
└── requirements.txt

🛠️ Stack

<div align="center">

Layer

Technology

Core Language

Python

Data Processing

Pandas

Configuration

YAML

Execution

argparse CLI

Text Processing

regex + Unicode normalization

Storage Format

CSV

Engineering Style

modular, script-driven, reproducible

</div>

<details>
<summary><b>🔭 Production evolution</b></summary>

<br/>

The current repository implements the data preparation foundation.

A stronger production evolution can build directly on top of this layer:

processed multilingual data
        ↓
transformer fine-tuning
        ↓
task-specific evaluation
        ↓
cross-language robustness checks
        ↓
semantic drift measurement
        ↓
experiment tracking
        ↓
model comparison dashboard

High-value additions include:

Hugging Face Transformers · XLM-R / mBERT baselines · embedding drift analysis · MLflow · data validation · unit tests · evaluation dashboards · cross-lingual robustness metrics

</details>

<div align="center">

From language mixing → to reliable ML inputs

RAW TEXT → NORMALIZE → ALIGN LABELS → STRUCTURE → MODEL-READY DATA

Built for multilingual AI, robust model experimentation, and data-centric machine learning.

</div>
