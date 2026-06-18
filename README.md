# Application Rationalization LangGraph ECR Agent

This repository runs Application Rationalization ECR analysis on an application inventory workbook. It groups applications by L3 business capability, assigns short Function tags, and recommends whether each application should be Retained, Eliminated, or Consolidated.

The current packaged approach is the calibrated no-web-search version. It uses only the client inventory, L3 cluster context, deterministic validation, and the calibration notes in `calibration/prior_ecr_calibration.md`. Web search is intentionally disabled because the tested search path increased API calls and cost without improving recommendation quality.

## What The Agent Produces

The final output is an Excel workbook in `output/` with two sheets:

- `Summary`: run timestamp, total apps, recommendation counts, L3 counts, retry-cap clusters, and capability-loss warnings.
- `ECR Results`: one row per input app with Function, Recommendation, Rationale, App to be Retained, and Capability Loss if Eliminated.

## Architecture

The workflow is implemented as a LangGraph state machine:

1. Agent 1 assigns a 2 to 4 word Function tag for every app inside an L3 cluster.
2. A hybrid validator checks Function tags with deterministic Python rules plus an LLM review.
3. Agent 2 recommends Retain, Eliminate, or Consolidate for every app in that L3 cluster.
4. Deterministic guards repair unsafe ECR outputs, such as an Eliminate target outside the cluster.
5. Function mismatches in Eliminate or Consolidate groups can route back to Agent 1.
6. The output writer creates the formatted Excel workbook and Summary sheet.

The retry budget is shared across the graph. It is capped at five loops and increments in one graph node only.

## Quick Start

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` with your OpenAI-compatible endpoint and key:

```env
OPENAI_BASE_URL=https://your-openai-compatible-gateway/v1
OPENAI_API_KEY=replace-with-your-key
OPENAI_MODEL=gpt-5.1
VALIDATOR_MODEL=gpt-5.1

INPUT_FILE=input/your_inventory.xlsx
INPUT_SHEET=Sheet1
OUTPUT_DIR=output
LOG_DIR=logs
ENABLE_WEB_SEARCH=false
```

Place your inventory workbook in `input/`, then run:

```powershell
.\.venv\Scripts\python.exe -m src.orchestrator
```

You can also process one L3 cluster for a quicker test:

```powershell
.\.venv\Scripts\python.exe -m src.orchestrator "Data Integration"
```

PowerShell helper scripts are included:

```powershell
.\scripts\setup_venv.ps1
.\scripts\run_ecr.ps1
.\scripts\run_ecr.ps1 -L3 "Data Integration"
.\scripts\run_tests.ps1
```

## Input Workbook

Required logical columns after normalization:

- `Name` or supported aliases such as `App Name`, `Application Name`, or `System Name`
- `Vendor` or `Vendor Name`, optional but recommended
- `Description` or `Application Description`
- `L1`
- `L2`
- `L3`

Rows without an app name or L3 are ignored.

## Output Columns

`ECR Results` contains:

1. App Name
2. Final L3
3. Function
4. Recommendation
5. Rationale
6. App to be Retained
7. Capability Loss if Eliminated

For clean replacements and Consolidate decisions, Capability Loss is normally blank. It is used as a warning flag only when elimination would lose a specific business capability that the retained app does not cover.

## Calibration

The calibration file captures patterns learned from prior ECR examples. It should guide the style and thresholds of analysis, but the current portfolio remains the source of truth. Do not blindly reuse old recommendations across clients.

## Web Search

`ENABLE_WEB_SEARCH=false` is the expected setting for this version. The included `src/web_search.py` is intentionally inert. No Tavily, SerpAPI, DuckDuckGo, or other third-party search SDK is required.

## Repository Hygiene

Do not commit `.env`, real inventory workbooks, generated outputs, logs, or `.venv`. The included `.gitignore` keeps those out by default.

The most recent local reference run before packaging was `output/Citizen_bank_ECR_ecr_results_20260510_130954.xlsx` with 550 rows, 29 Eliminate, 33 Consolidate, and 488 Retain. That workbook is not included in this ZIP.
