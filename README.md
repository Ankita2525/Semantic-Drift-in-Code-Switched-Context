<div align="center">

<img src="./semantic-drift-banner.svg" width="100%" alt="Semantic Drift - Multilingual AI data pipeline" />

<br/>

<img src="https://img.shields.io/badge/4-AI%20Tasks-7C5CFC?style=for-the-badge" />
<img src="https://img.shields.io/badge/4-Language%20Pairs-00AFC8?style=for-the-badge" />
<img src="https://img.shields.io/badge/4%2C823-Processed%20LID%20Samples-13A67D?style=for-the-badge" />
<img src="https://img.shields.io/badge/CLI-Reproducible-F59E0B?style=for-the-badge" />

<br/><br/>



A model-enablement pipeline for multilingual and code-switched AI systems

Data quality · token-label integrity · multilingual preprocessing · reproducible experiment inputs

</div>

🎯 The problem

Real-world language is messy. People switch languages mid-sentence, use slang, handles, URLs, emojis, named entities, and inconsistent formatting.

For multilingual AI systems, that noise can damage training quality, token supervision, evaluation consistency, and robustness.

Semantic Drift in Code-Switched Context addresses the layer before model training: turning raw mixed-language data into clean, aligned, structured datasets that downstream ML experiments can trust.

Positioning: this is not only text cleaning - it is the data-quality and experiment-enablement layer of a multilingual AI workflow.

⚡ AI pipeline

<div align="center">

<table>
<tr>
<td align="center"><b>01</b><br/>RAW CORPUS<br/><sub>task + language + split</sub></td>
<td align="center">➜</td>
<td align="center"><b>02</b><br/>NORMALIZE<br/><sub>Unicode + text cleanup</sub></td>
<td align="center">➜</td>
<td align="center"><b>03</b><br/>ALIGN<br/><sub>tokens + labels</sub></td>
<td align="center">➜</td>
<td align="center"><b>04</b><br/>STRUCTURE<br/><sub>processed CSV</sub></td>
<td align="center">➜</td>
<td align="center"><b>05</b><br/>MODEL READY<br/><sub>training / evaluation</sub></td>
</tr>
</table>

</div>

🧠 What the pipeline supports

<table>
<tr>
<td width="25%" align="center"><b>🌐 LID</b><br/><sub>Language Identification</sub></td>
<td width="25%" align="center"><b>🏷️ NER</b><br/><sub>Named Entity Recognition</sub></td>
<td width="25%" align="center"><b>🧩 POS</b><br/><sub>Part-of-Speech Tagging</sub></td>
<td width="25%" align="center"><b>💬 SA</b><br/><sub>Sentiment Analysis</sub></td>
</tr>
</table>

<div align="center">

Language combinations



</div>

🧬 Engineering core

<table>
<tr>
<td width="33%" valign="top">

🗂️ Config-driven data registry

Dataset selection is separated by:

task · language · train/validation/test

The registry lives in configs/data.yaml, keeping dataset routing out of execution logic.

</td>
<td width="33%" valign="top">

🧹 Noise-aware normalization

The preprocessing layer handles:

Unicode NFKC · URLs · HTML · mentions · hashtags · emojis · whitespace · lowercasing

</td>
<td width="33%" valign="top">

🔗 Label-safe cleaning

When cleaning removes an empty token, its aligned supervision is removed with it.

That preserves token ↔ language-ID ↔ entity-label integrity instead of corrupting token-level training data.

</td>
</tr>
</table>

🔍 From noisy text to ML-ready structure

RAW CODE-SWITCHED SAMPLE
        │
        ├── words
        ├── language IDs
        └── entity labels
        │
        ▼
normalize + remove noisy surface forms
        │
        ▼
preserve aligned supervision
        │
        ▼
CLEAN STRUCTURED DATASET
        │
        ▼
downstream multilingual model experiment

The repository includes a processed Hindi-English language-identification training artifact with 4,823 rows, demonstrating the pipeline end to end.

💻 Reproducible execution

python scripts/execute.py \
  --task lid \
  --lang hineng \
  --variant train \
  --file_format csv

Output:

data/processed/lid_hineng_train.csv

The CLI makes the same preparation flow reusable across supported tasks, language pairs, and dataset splits.

🏗️ Project structure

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

🛠️ Built with

<div align="center">

Python  •  Pandas  •  YAML  •  argparse  •  Regex  •  Unicode normalization

</div>

<details>
<summary><b>🚀 Where this can evolve</b></summary>

<br/>

The current repository implements the data-preparation foundation. A modern extension can layer model experiments directly on top of it:

XLM-R / mBERT baselines → fine-tuning → cross-language evaluation → embedding / semantic-drift analysis → experiment tracking → robustness dashboard

These are natural next steps, not features claimed by the current codebase.

</details>

<div align="center">

From mixed-language noise to trustworthy ML inputs.

CODE-SWITCHED DATA → CLEAN → ALIGN → STRUCTURE → MODEL

Multilingual AI · Data-Centric ML · Robustness Infrastructure

</div>
