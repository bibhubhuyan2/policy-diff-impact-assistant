# Policy & Document Comparison Assistant

Hackathon prototype for comparing two policy documents: a legacy PDF and a modernized PDF. The assistant highlights clause-level differences, performs semantic comparison, explains likely regulatory impact, and generates a timestamped HTML report.

## Challenge

Build an AI tool that compares two policy documents, highlights differences, and explains regulatory impact.

Core flow:

```text
Upload / provide 2 PDFs
-> Extract text
-> Split into clauses
-> Match clauses semantically
-> Highlight text differences
-> Explain regulatory impact
-> Generate HTML report
```

## Key Features

- PDF text extraction with PyMuPDF
- Clause segmentation for policy-style documents
- Text diff highlighting for added, removed, and modified content
- Semantic clause matching with PyTorch + Transformers
- Optional local LLM analysis through Ollama
- Rule-based fallback if the LLM is unavailable
- AMD ROCm-friendly execution
- No database
- No PostgreSQL
- No ChromaDB
- No persistent FAISS/vector store
- No stored embeddings or metadata
- Timestamped HTML report only

## Files

```text
Policy_Comparison_Assistant.ipynb   Main runnable notebook
requirements.txt                    Python dependencies excluding ROCm PyTorch
README.md                           Project setup and usage guide
```

## AMD ROCm Setup

Install ROCm-enabled PyTorch first. Choose the command that matches your ROCm version.

Example for ROCm 6.1:

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/rocm6.1
```

Then install the remaining dependencies:

```bash
pip install -r requirements.txt
```

Then restart the Jupyter kernel.

## Optional Local LLM

The notebook can use Ollama for regulatory impact explanations.

Install and run Ollama, then pull a model:

```bash
ollama pull llama3.1:8b
ollama serve
```

Default configuration inside the notebook:

```python
LLM_PROVIDER = "ollama"
OLLAMA_BASE_URL = "http://localhost:11434"
OLLAMA_MODEL = "llama3.1:8b"
```

To run without an LLM, set:

```python
LLM_PROVIDER = "none"
```

The notebook will use the rule-based impact analyzer.

## How To Run

1. Open `Policy_Comparison_Assistant.ipynb`.
2. Install dependencies if needed.
3. Restart the kernel after installing packages.
4. Run the main implementation cell.
5. Use either PDF paths or the optional upload widget.
6. Run comparison.
7. Generate the timestamped HTML report.

Example PDF path workflow:

```python
LEGACY_PDF_PATH = "legacy_policy.pdf"
MODERN_PDF_PATH = "modernized_policy.pdf"

REGULATORY_CONTEXT = ""

legacy_text = read_pdf_file(LEGACY_PDF_PATH)
modern_text = read_pdf_file(MODERN_PDF_PATH)

result = compare_documents(
    legacy_text,
    modern_text,
    regulatory_context=REGULATORY_CONTEXT,
)

display_dashboard(result, max_items=10)
html_report_path = save_html_report(result, output_dir="comparison_outputs")
html_report_path
```

Generated report example:

```text
comparison_outputs/policy_comparison_report_20260615_103045.html
```

## Output

The project generates only an HTML report.

It does not generate:

- JSON report
- Excel / XLSX report
- Persistent embedding files
- Metadata database

## Troubleshooting

### Scanned PDFs extract no text

PyMuPDF extracts embedded text. If the PDFs are scanned images, run OCR first or add a Tesseract OCR preprocessing step.

## Team

Team Name: `team-3072`

| Name | Email | Role |
| Bibhu Prasad Bhuyan | bibhu.b@tcs.com | Developer |
| Sibasish Pal | sibasish.pal@tcs.com | Developer |
| Ratikanta Samal | ratikanta.samal@tcs.com | Developer |

## Summary

Policy & Document Comparison Assistant helps reviewers move from “what changed?” to “what risk does this change create?” while keeping the workflow private, stateless, and lightweight for AMD ROCm environments.
