# Replication_News-based-Aggregated-Anti-Corruption-Index-AACI-
This repository contains a Python replication of the media-based Anti-Corruption Article Index (AACI) constructed in Hoang et al. (2022), applied to the Vietnamese legal-news outlet Dân Trí. It scrapes article content, applies keyword-based filtering to identify anti-corruption coverage, and aggregates the results into a yearly index. The keyword list has been revised from the original specification using domain expertise in Vietnamese criminal law to improve classification precision. Code was developed with AI assistance (Claude, Anthropic) and is made available for reference purposes only.

## Overview

The pipeline covers the following stages:
1. **Web scraping** — Collects article links and full-text content from Dantri's legal affairs section (`/phap-luat`) using date-range pagination, with weekly chunking to stay within the site's 30-page display limit.
2. **Keyword filtering** — Scores each article against a set of keyword combination groups drawn from the original study. A context-aware blacklist is applied before matching to suppress false positives arising from institutional department names that incidentally contain target terms.
3. **Index aggregation** — Sums keyword-match scores by year to produce the final AACI time series.

### Outputs

| File | Description |
|---|---|
| `dantri_raw/*.csv` | Raw weekly scrape batches |
| `dantri_collection.csv` | Merged, deduplicated raw dataset |
| `dantri_processed.csv` | Cleaned dataset (invalid dates removed) |
| `dantri_result.xlsx` | Articles with positive AACI scores and matched keyword groups |
| `dantri_AACI_yearly.xlsx` | Final yearly Anti-Corruption Article Index |

---

## Original Study

This code is written to replicate the data construction procedure described in:

> Hoang, K., Doan, H. T., Tran, T. T., Nguyen, T. X., & Le, A. Q. (2022). Anti-corruption campaign and firm financial performance: Evidence from Vietnam firms. *Evaluation Review*, 46(1), 3–40. https://doi.org/10.1177/0193841X211072707

The replication code for the original study is available at: [https://github.com/doanhieu1986/Anti-Corruption-VN-Code](https://github.com/doanhieu1986/Anti-Corruption-VN-Code). This repository covers the Dantri scraping component; replication of the VnExpress and Nhân Dân components is ongoing.

### Amendment to the Original Keyword List

While this project follows the original authors' index construction methodology, it departs from their specification in one respect: the keyword combination list used to identify anti-corruption articles has been revised.

An initial review of word_combination_original.xlsx revealed that several keyword combinations are broad enough to generate false positives — articles that satisfy the keyword criteria but are substantively unrelated to corruption. The original keyword list is broad by design, which risks capturing articles that merely reference corruption in passing — such as commentary on a known corruption case, or non-corruption criminal cases that share incidental keywords.

To address this, the keyword list has been refined using domain expertise in Vietnamese criminal law — specifically, Chapter XXIII of the 2015 Penal Code and Resolution 03/2020/NQ-HĐTP of the Supreme People's Court, which govern corruption offences and their legal interpretation. The revised combinations prioritise terms that are legally specific to corruption trials and that do not ordinarily appear in the coverage of other criminal matters, such as "tham ô tài sản", "nhận hối lộ", "lợi dụng chức vụ quyền hạn", "vụ lợi", and "tịch thu của hối lộ", combined where appropriate with procedural actors (VKSND, TAND) to further restrict matches to formal trial coverage.

---

## Use of AI Assistance

This code was developed with the assistance of **Claude** (Anthropic), a large language model, which contributed to code writing, debugging, and pipeline design. Index construction logic follows the original paper. The use of AI assistance is disclosed in the interest of transparency and reproducibility.

---

## Purpose and Disclaimer

This repository is intended **solely as a portfolio demonstration** of the author's ability to apply programmatic methods — including web scraping, text processing, and data pipeline construction — to empirical economic research questions. It is not a peer-reviewed contribution, does not claim to improve upon the original study, and should not be cited as an independent research output.

---

## Requirements

```
requests
beautifulsoup4
pandas
openpyxl
```

Install with:

```bash
pip install requests beautifulsoup4 pandas openpyxl
```

---

## Usage

1. Clone the repository and open Web_scraping_fixed.ipynb in Jupyter.
2. Update BASE_DIR in Cell 1 to your local working directory.
3. Place word_combination_original.xlsx and word_combination_revised.xlsx in BASE_DIR.
4. Run cells sequentially (Cell 1 → Cell 10).
5. Adjust start_date and end_date in Cell 4 for your target period (original study: 2006–2019).

---

## Repository Structure

```
├── Web_scraping_fixed.ipynb        # Main pipeline notebook
├── word_combination_original.xlsx  # Keyword groups from the original study
├── word_combination_revised.xlsx   # Revised keyword groups (this study)
├── dantri_raw/                     # Weekly scrape outputs (generated)
├── dantri_collection.csv           # Merged raw data (generated)
├── dantri_processed.csv            # Cleaned data (generated)
├── comparison_2020.xlsx            # Side-by-side keyword comparison output (generated)
├── dantri_result.xlsx              # Filtered articles (generated)
└── dantri_AACI_yearly.xlsx         # Final index, both keyword lists (generated)
```
