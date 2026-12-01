# Atlas — AI-Powered Company Research Assistant

Atlas is a GenAI-powered company research assistant that combines document-based question answering, financial table analysis, hybrid information retrieval, and automated research report delivery.

It enables users to upload company documents and financial datasets, ask questions across multiple companies, inspect supporting evidence, and generate structured research reports that can be delivered through an n8n email automation workflow.

The application is built using Python, LangChain, Gradio, DeepSeek, FAISS, ChromaDB, Pandas, and n8n.

---

## Application Preview

### Atlas — Company Research Assistant

![Atlas application interface](Working%20Evidence/Atlas_app.png)

Atlas provides a unified interface to upload company documents and financial datasets, configure retrieval settings, ask research questions, compare companies, and inspect supporting evidence.

### Automated Research and Email Delivery

![Atlas n8n workflow](Working%20Evidence/Atlas%20Automated%20reporting%20using%20n8n.png)

The n8n integration automates the report-generation and email-delivery process through a webhook-based workflow.

### Workflow Execution Evidence

![n8n workflow execution](Working%20Evidence/n8n%20execution%20evidence.png)

---

## Key Features

### 1. Document-Based Question Answering

- Upload PDF and TXT documents.
- Extract and split document content into overlapping text chunks.
- Generate embeddings using a local Hugging Face sentence-transformer model.
- Retrieve relevant passages using FAISS or ChromaDB.
- Display supporting document evidence with source references.

### 2. Hybrid Information Retrieval

Atlas supports multiple retrieval strategies:

- **Dense retrieval:** Semantic similarity search using vector embeddings.
- **Keyword retrieval:** BM25-based lexical search.
- **Hybrid retrieval:** Combines dense and keyword retrieval using Reciprocal Rank Fusion (RRF).
- **Cross-encoder reranking:** Reorders retrieved passages based on query-document relevance.

Users can select the vector store and enable or disable hybrid retrieval and reranking.

### 3. Structured Financial Table Analysis

- Upload CSV and Excel datasets.
- Process Excel worksheets as individual tables.
- Use Pandas for data processing and calculations.
- Use DeepSeek to propose structured analytical plans.
- Validate generated plans using Pydantic.
- Execute only permitted operations, such as aggregations, grouping, and filtering.
- Display calculation evidence alongside generated answers.

The LLM proposes a structured analytical plan rather than generating arbitrary executable Python code. The backend validates the plan before Pandas executes the permitted operations.

### 4. Multi-Company Research

- Upload documents and datasets for multiple companies.
- Select companies for comparison.
- Analyze document and tabular evidence together.
- Ask questions involving financial performance and business information.
- Inspect the supporting evidence behind generated answers.

### 5. Automated Research Report Delivery with n8n

Atlas includes an extended application (`app_n8n.py`) that integrates with an n8n workflow.

The automation process:

1. User requests an email research report through the Atlas interface.
2. Atlas generates a fresh research analysis using uploaded company documents and tables.
3. Atlas sends the report data to an n8n webhook.
4. n8n validates the incoming request.
5. DeepSeek structures the analysis into a professional company research report.
6. The report is converted into HTML-compatible email content.
7. The email is sent using the configured SMTP account.
8. n8n returns a success or error response to Atlas.

The exported n8n workflow is included in this repository:

`Atlas - Automated Research & Email.json`

---

## System Architecture

Atlas contains two primary analytical pipelines.

### Document Retrieval Pipeline

```text
PDF / TXT Documents
        |
        v
Text Extraction
        |
        v
Text Chunking
        |
        v
Hugging Face Embeddings
        |
        v
FAISS / ChromaDB
        |
        v
Dense Retrieval
        |
        +----------------------+
        |                      |
        v                      v
     BM25 Search          Dense Results
        |                      |
        +----------+-----------+
                   |
                   v
          Reciprocal Rank Fusion
                   |
                   v
          Cross-Encoder Reranking
                   |
                   v
          Relevant Document Evidence
```

### Tabular Analytics Pipeline

```text
CSV / Excel Files
        |
        v
Pandas DataFrames
        |
        v
DeepSeek Analytical Planning
        |
        v
Structured Analysis Plan
        |
        v
Pydantic Validation
        |
        v
Backend Operation Validation
        |
        v
Pandas Calculations
        |
        v
Verified Calculation Evidence
```

### Answer Generation

```text
Document Evidence
        +
Calculation Evidence
        |
        v
   DeepSeek LLM
        |
        v
  Research Answer
        |
        v
Answer + Supporting Evidence
        |
        v
     Gradio UI
```

### n8n Automation Pipeline

```text
Atlas Application
        |
        v
    Webhook
        |
        v
 Request Validation
        |
        v
 DeepSeek Report Generation
        |
        v
 Markdown to HTML
        |
        v
    SMTP Email
        |
        v
 Success / Error Response
        |
        v
 Atlas Application
```

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Application Interface | Gradio |
| LLM | DeepSeek |
| LLM Framework | LangChain |
| Embedding Model | Sentence Transformers |
| Vector Databases | FAISS, ChromaDB |
| Keyword Retrieval | BM25 |
| Retrieval Fusion | Reciprocal Rank Fusion |
| Reranking | Cross-Encoder |
| Data Analysis | Pandas, NumPy |
| Structured Validation | Pydantic |
| Document Processing | PyPDF |
| Excel Processing | OpenPyXL |
| Workflow Automation | n8n |
| Email Delivery | SMTP |

---

## Repository Structure

```text
Atlas-AI-Company-Assistant/
│
├── app.py
├── app_n8n.py
├── backend.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── Atlas - Automated Research & Email.json
│
├── Atlas_AI_Company_Assistant.ipynb
│
├── sample_data/
│   ├── apple_financials.csv
│   ├── apple_summary.txt
│   ├── microsoft_financials.xlsx
│   ├── microsoft_summary.txt
│   ├── alphabet_financials.xlsx
│   └── alphabet_summary.txt
│
└── Working Evidence/
    ├── Atlas_app.png
    ├── Atlas Automated reporting using n8n.png
    ├── n8n execution evidence.png
    └── Gmail - Atlas Research Report -Alphabet, Apple, Microsoft.pdf
```

### Main Files

- `app.py`: Main Gradio application.
- `app_n8n.py`: Extended Gradio application with n8n email automation.
- `backend.py`: Core backend logic for document processing, retrieval, structured planning, validation, and calculations.
- `requirements.txt`: Python dependencies.
- `.env.example`: Example environment configuration.
- `Atlas - Automated Research & Email.json`: Exported n8n workflow.
- `Atlas_AI_Company_Assistant.ipynb`: Learning notebook and project walkthrough.
- `sample_data/`: Sample company documents and financial datasets.
- `Working Evidence/`: Application screenshots and workflow execution evidence.

---

## Installation and Setup

### Prerequisites

- Python 3.11 or 3.12 (64-bit)
- Git
- DeepSeek API key
- Internet connection for DeepSeek API access and initial model downloads

### 1. Clone the Repository

```bash
git clone https://github.com/HuzaifaZaidi/Atlas-AI-Company-Assistant.git

cd Atlas-AI-Company-Assistant
```

### 2. Create a Virtual Environment

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv

.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file by copying `.env.example`.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Open `.env` and add your DeepSeek API key:

```env
DEEPSEEK_API_KEY=your_deepseek_api_key

DEEPSEEK_MODEL=deepseek-flash
DEEPSEEK_API_BASE=https://api.deepseek.com

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
RERANK_MODEL=cross-encoder/ms-marco-MiniLM-L-6-v2

N8N_WEBHOOK_URL=http://localhost:5678/webhook/atlas-report
```

Never commit your `.env` file or expose API keys in the repository.

**Configuration note:** The current `app_n8n.py` uses a local webhook URL defined in the source code. To use a different n8n webhook address, update `N8N_WEBHOOK_URL` in that file accordingly.

### 5. Run the Main Application

```bash
python app.py
```

Open:

http://127.0.0.1:7860

Keep the terminal running while using the application.

### 6. Run the n8n-Integrated Application

Import the workflow JSON file into your n8n instance:

`Atlas - Automated Research & Email.json`

Configure the required DeepSeek and SMTP credentials in n8n, activate the workflow, and ensure its webhook is available at the URL configured in `app_n8n.py`.

Then run:

```bash
python app_n8n.py
```

Open:

http://127.0.0.1:7860

Use the Email Research Report section to generate and send a report.

---

## How to Use Atlas

1. Launch the Gradio application.
2. Enter a company name.
3. Upload its PDF, TXT, CSV, or Excel files.
4. Provide reporting-basis information for tabular datasets, including currency, units, reporting period, and row-level meaning.
5. Select the companies you want to analyze.
6. Choose Documents, Tables, or Both as the evidence source.
7. Configure FAISS or ChromaDB retrieval.
8. Enable hybrid retrieval or reranking if required.
9. Ask a research question.
10. Inspect the generated answer and supporting evidence.

For automated reporting, launch `app_n8n.py`, select the companies, enter the recipient email address, and use the Email Report button.

---

## Design Decisions

### Why Hybrid Retrieval?

Dense retrieval captures semantic similarity, while BM25 helps identify exact keywords, names, and financial terminology. Combining both approaches can improve retrieval coverage.

### Why Cross-Encoder Reranking?

Initial retrieval methods identify candidate passages. A cross-encoder evaluates query-passage relevance more directly and can improve the ordering of retrieved evidence.

### Why Structured LLM-to-Pandas Execution?

Allowing an LLM to generate arbitrary executable code introduces unnecessary execution risk. Atlas instead uses a structured analytical plan, validates it, and executes a restricted set of supported operations through Pandas.

### Why Separate Document and Table Pipelines?

Unstructured documents and structured financial datasets require different processing strategies. Keeping their pipelines separate allows Atlas to retrieve textual evidence and perform numerical calculations using appropriate methods.

---

## Current Limitations

- Uploaded files, workspaces, and indexes are stored in memory and are lost when the application server restarts.
- DeepSeek API access is required for LLM-based analysis.
- Initial embedding and reranking model downloads require an internet connection.
- Scanned PDFs require OCR preprocessing, which is not included.
- Tabular analysis supports a restricted set of validated operations rather than arbitrary code execution.
- Joins and forecasting are not currently supported.
- The application is designed as a local research assistant prototype, not a production multi-user deployment.
- The n8n integration requires a separately running n8n instance and configured credentials.

---

## Future Improvements

- Persistent storage for uploaded documents and vector indexes.
- OCR support for scanned documents.
- Expanded analytical operations and support for additional structured data sources.
- More comprehensive retrieval and answer-quality evaluation.
- Improved deployment and resource management.
- Authentication and access control for multi-user usage.

---

## Project Evidence

- [View the Atlas application screenshot](Working%20Evidence/Atlas_app.png)
- [View the n8n workflow screenshot](Working%20Evidence/Atlas%20Automated%20reporting%20using%20n8n.png)
- [View n8n execution evidence](Working%20Evidence/n8n%20execution%20evidence.png)
- [View sample generated research report](Working%20Evidence/Gmail%20-%20Atlas%20Research%20Report%20-Alphabet%2C%20Apple%2C%20Microsoft.pdf)

---

## Author

**Huzaifa Zaidi**

GitHub: https://github.com/HuzaifaZaidi

Project Repository: https://github.com/HuzaifaZaidi/Atlas-AI-Company-Assistant
