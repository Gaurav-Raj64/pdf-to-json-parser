# 📊 PDF Parsing & Extraction Pipeline

This project is a refined PDF parser that uses **LLM (GPT Vision)** as the primary extraction engine, with **Camelot** and **pdfplumber** as fallbacks for table detection. It normalizes text into structured JSON while preserving sections, subsections, paragraphs, tables, and charts.

---

## 🚀 Features
- **LLM-based extraction** → Uses `gpt-4o-mini` (via OpenRouter) to parse page images into structured JSON.
- **Fallback support** → If GPT misses tables, automatically falls back to `camelot` or `pdfplumber`.
- **Paragraph normalization** → Fixes broken/split paragraphs, merges duplicates, and keeps formatting intact.
- **Header/footer cleaning** → Ignores decorative page headers (e.g., *MONTHLY MARKET UPDATE*) and footers/disclaimers.
- **Multi-content support** → Extracts paragraphs, tables, and charts into a unified JSON schema.
- **Scalable** → Tested on multi-page (200+ pages) PDF reports.

---

## 📦 Tech Stack
- [Python 3.9+](https://www.python.org/)
- [PyMuPDF (fitz)](https://pymupdf.readthedocs.io/) → Page rendering
- [Pillow](https://pillow.readthedocs.io/) → Image handling
- [OpenAI via OpenRouter](https://openrouter.ai/) → GPT vision parsing
- [Camelot](https://camelot-py.readthedocs.io/) → Table extraction
- [pdfplumber](https://github.com/jsvine/pdfplumber) → Fallback table parsing

---

## 🛠 Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/yourusername/pdf-parsing-pipeline.git
   cd pdf-parsing-pipeline
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # (Windows: venv\Scripts\activate)
   pip install -r requirements.txt
   ```

3. Install system dependencies (for Camelot):
   ```bash
   sudo apt-get install ghostscript python3-tk
   ```

4. Set your **OpenRouter API key**:
   ```bash
   export OPENROUTER_API_KEY="sk-or-v1-xxxxxxxx"
   ```

---

## 📂 Usage

Run the parser on your input PDF:
```bash
python refined_pdf_parser_final.py
```

- Input PDF path: `Test.pdf` (configurable in script)
- Output JSON path: `output_final.json`

---

## 📑 Output Schema

The parser outputs structured JSON:

```json
{
  "page_number": 2,
  "content": [
    {
      "type": "paragraph",
      "section": "Equity Market",
      "sub_section": "Outlook",
      "data": {
        "text": "The equity markets showed resilience..."
      }
    },
    {
      "type": "table",
      "section": "Debt Market",
      "sub_section": "Spread Movement",
      "data": {
        "description": "Spread Movement table",
        "table_data": [["AAA", "8.5"], ["AA", "9.2"]]
      }
    },
    {
      "type": "chart",
      "section": "Debt Market",
      "sub_section": "10 Year Benchmark Bond Movement",
      "data": {
        "description": "Bond yield movement",
        "table_data": [["Jan", "7.1"], ["Feb", "7.3"]]
      }
    }
  ]
}
```

---

## 🧹 Normalization Rules
- Consecutive paragraphs with same section/subsection may be merged.
- Exact duplicates are removed.
- Overlapping text (due to OCR/GPT errors) is resolved by keeping the longest.

---

## ⚠️ Notes
- Ensure good DPI (`200+`) for clean rendering and accurate GPT extraction.
- GPT **may hallucinate** if prompt is weak — this repo includes strict prompt engineering to avoid it.
- Fallback ensures no tables are missed even if GPT fails.

---

## 📜 License
MIT License © 2025
