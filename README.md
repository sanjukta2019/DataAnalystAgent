# DataAnalystAgent
An API that uses LLMs to source, prepare, analyze, and visualize any data.

Need to run the api.py and apply the api keys details. 
DataAnalystAgent
DataAnalystAgent is an AI-powered data analysis assistant that accepts raw files or web sources, automatically extracts structured tables, cleans numeric fields, and returns analysis-ready CSV outputs plus metadata summaries for downstream use.
​

Features
Automated extraction of tables from CSV, HTML, JSON, databases, archives, and PDFs using DuckDB and Tabula-based pipelines.
​

Smart web scraping that detects the main data table on a page with LLM-guided HTML analysis and fallback strategies.
​

Numeric field cleaning (currencies, percentages, mixed text-numeric columns) to standardize data types for analysis.
​

PDF pipeline that groups tables by similar headers, merges them, and saves consolidated CSVs with source tracking.
​

Unified data summary generator that lists all discovered tables, schemas, sample rows, and generated CSVs for the LLM or user.
​

Project structure
app.py – FastAPI app exposing the main /aianalyst endpoint for uploading files and triggering the agent workflow.
​

data_scrape.py – Web scraping and HTML table extraction utilities, including LLM-guided strategy selection.
​

prompts/ – Prompt templates for task breaking and extraction guidance used by the agent.
​

.railway/apt.txt – Runtime dependencies configuration for Railway deployment.
​

How it works
User uploads files (CSV, HTML, JSON, DB, ZIP, PDF) or specifies a web URL to analyze.
​

The agent classifies inputs, runs DuckDB/Tabula/web-scraping pipelines to extract tables and tiny samples.
​

Numeric and summary-row cleaning is applied to produce tidy DataFrames suitable for downstream modeling.
​

The system writes cleaned CSVs to a temporary workspace and produces a JSON summary describing all outputs.
​

Installation
bash
git clone https://github.com/<your-username>/DataAnalystAgent.git
cd DataAnalystAgent

# (optional) create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install -r requirements.txt
If using Railway, deployment will install packages from .railway/apt.txt automatically.
​

Running locally
bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
Then open:

FastAPI docs: http://localhost:8000/docs

Health or root route if implemented in app.py.
​

API usage
Endpoint: POST /aianalyst
​

Request: multipart form-data with one or more file fields (CSV/HTML/JSON/ZIP/PDF/DB) and optional configuration fields.
​

Response: JSON payload containing:

List of generated CSV filenames and paths.
​

Table shapes, column names, inferred types, and sample rows.
​

Metadata such as source URLs, total sources, and extraction methods.
​

Typical workflow
Upload a messy dataset or paste a URL with embedded tables.
​

Retrieve the cleaned CSV file(s) and metadata from the response.
​

Load the CSV into your notebook or BI tool for further analysis or modeling.
​

License
This project is distributed under the license specified in the LICENSE file in the repository root.
