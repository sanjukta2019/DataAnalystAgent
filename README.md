# DataAnalystAgent

**DataAnalystAgent** is an AI-powered data-analysis API that uses LLMs and data-processing pipelines to source, extract, clean, analyze, and prepare data from uploaded files or web sources.

It accepts raw data from files or URLs, extracts structured tables, cleans numeric fields, and produces analysis-ready CSV files along with metadata summaries for downstream analysis, visualization, notebooks, or BI tools.

> **Note:** Before running the application, configure the required API keys and environment variables used by the LLM provider or external services.

---

## Features

### Multi-Source Data Extraction

Extracts structured tables from supported sources, including:

- CSV files
- HTML files and web pages
- JSON files
- Database files
- ZIP archives
- PDF documents

The project uses DuckDB-based processing and Tabula-based PDF extraction pipelines where applicable.

### Smart Web Scraping

- Accepts a web URL as an input source.
- Detects relevant HTML tables on a webpage.
- Uses LLM-guided HTML analysis to identify useful data.
- Includes fallback extraction strategies when the main table is not detected automatically.

### Data Cleaning

- Cleans numeric fields such as currencies, percentages, and text-number combinations.
- Converts inconsistent numeric formats into analysis-ready data types.
- Removes or handles summary rows when appropriate.
- Produces tidy DataFrames suitable for further analysis or modeling.

### PDF Table Processing

- Extracts tables from PDF documents.
- Groups tables with similar headers.
- Merges compatible extracted tables.
- Saves consolidated CSV files with source-tracking information.

### Data Summary Generation

Generates a unified summary of processed data, including:

- Discovered tables.
- Table schemas and column names.
- Inferred data types.
- Table dimensions.
- Sample rows.
- Generated CSV output files.
- Source URLs and extraction methods.

---

## How It Works

1. The user uploads one or more files or provides a web URL.
2. The API classifies the input source and selects the appropriate extraction pipeline.
3. The system extracts tables using DuckDB, PDF-processing tools, or web-scraping utilities.
4. Numeric fields and summary rows are cleaned to produce structured, analysis-ready DataFrames.
5. Cleaned tables are saved as CSV files in a temporary workspace.
6. The API returns a JSON summary containing output files, schemas, sample rows, and source metadata.

---

## Supported Inputs

| Source Type | Supported Formats |
|---|---|
| Structured files | CSV, JSON |
| Web sources | HTML files, web URLs |
| Documents | PDF |
| Databases | Supported database files |
| Archives | ZIP files containing supported inputs |

> The exact supported database formats and PDF-extraction capability depend on the packages and configuration included in `requirements.txt`.

---

## Project Structure

```text
DataAnalystAgent/
├── app.py                 # FastAPI application and /aianalyst endpoint
├── data_scrape.py         # Web scraping and HTML-table extraction utilities
├── prompts/               # Prompt templates for planning and extraction guidance
├── .railway/
│   └── apt.txt            # System/runtime dependencies for Railway deployment
├── requirements.txt       # Python package dependencies
└── README.md              # Project documentation
```

---

## Installation

### 1. Clone the Repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/DataAnalystAgent.git
cd DataAnalystAgent
```

### 2. Create a Virtual Environment

Creating a virtual environment is recommended.

#### Windows Command Prompt

```cmd
python -m venv .venv
.venv\Scripts\activate
```

#### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure API Keys

Configure the API keys and required environment variables for your LLM provider or other external services before running the application.

For example, create a `.env` file if the project uses environment variables:

```env
OPENAI_API_KEY=your_api_key_here
```

> Do not commit `.env` files, API keys, tokens, or credentials to GitHub. Add `.env` to `.gitignore`.

---

## Running Locally

Start the FastAPI server with Uvicorn:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

The API will run locally at:

```text
http://localhost:8000
```

### API Documentation

After starting the server, open the automatically generated FastAPI documentation:

```text
http://localhost:8000/docs
```

You can use this page to inspect, test, and send requests to the API endpoints.

---

## API Usage

### Main Endpoint

```text
POST /aianalyst
```

### Request

Send a `multipart/form-data` request containing:

- One or more supported files, such as CSV, HTML, JSON, ZIP, PDF, or database files.
- Optional configuration fields.
- Optionally, a web URL if URL-based analysis is supported by the endpoint.

### Response

The API returns a JSON response that may include:

- Generated CSV file names and paths.
- Extracted table shapes.
- Column names and inferred data types.
- Sample rows from each extracted table.
- Source URLs and total sources processed.
- Extraction methods used.
- Metadata summaries for downstream LLM, notebook, or BI-tool use.

### Example Response Structure

```json
{
  "status": "success",
  "generated_csv_files": [
    "output/cleaned_table_1.csv",
    "output/cleaned_table_2.csv"
  ],
  "tables": [
    {
      "name": "cleaned_table_1",
      "rows": 120,
      "columns": 8,
      "column_names": [
        "date",
        "product",
        "revenue"
      ],
      "sample_rows": [
        {
          "date": "2026-01-01",
          "product": "Example Product",
          "revenue": 1250.50
        }
      ]
    }
  ],
  "metadata": {
    "total_sources": 1,
    "extraction_method": "csv_processing"
  }
}
```

> The actual response fields may differ depending on the implementation in `app.py`.

---

## Typical Workflow

1. Upload a messy dataset or provide a URL containing data tables.
2. Send the input to the `/aianalyst` endpoint.
3. Receive cleaned CSV file paths and metadata in the API response.
4. Load the generated CSV files into a notebook, dashboard, or BI tool.
5. Perform further analysis, visualization, or machine-learning tasks using the cleaned data.

---

## Railway Deployment

The project includes:

```text
.railway/apt.txt
```

This file can define required system-level dependencies for Railway deployment.

Railway installs Python dependencies from:

```text
requirements.txt
```

Ensure that all required environment variables and API keys are configured in the Railway project settings rather than stored in source code.

---

## Security Notes

- Never hard-code API keys or credentials in `app.py`.
- Add `.env`, virtual environments, temporary output folders, and generated files to `.gitignore`.
- Validate uploaded files before processing them.
- Apply file-size limits and supported-file-type validation before deployment.
- Treat URL fetching and archive extraction carefully to avoid unsafe or untrusted inputs.
- Do not return sensitive server paths or private data in production API responses.

---

## Future Improvements

- Add authentication and authorization for API access.
- Add file-size limits and upload validation.
- Add background processing for large PDF and archive files.
- Add persistent storage for generated CSV files and metadata.
- Add data visualizations and automated insight generation.
- Add support for additional database formats.
- Add caching for repeated web-source extraction.
- Add detailed logs, tracing, and extraction-error reporting.
- Add Docker support for consistent local and cloud deployment.

---

## License

Add your preferred license here, for example:

```text
MIT License
```
This project is distributed under the license specified in the LICENSE file in the repository root.
