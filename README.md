# Office File Translator

Translate Microsoft Office files using an LLM. This repo contains two Jupyter notebooks:

- `a_translate_excel_sheet.ipynb` — Translates all text cells across all sheets in an Excel workbook to German, preserving formatting. Uses a simple JSON cache to avoid re-translating text.
- `b_translate_word.ipynb` — Translates text in a Word document (paragraphs, tables, headers, and footers) to a chosen target language, aiming to preserve structure.

Both notebooks use an OpenAI-compatible API (configured via environment variables) and local files in the `data/` folder.

## Requirements

- Python 3.13 (Conda environment provided)
- Jupyter support (via `ipykernel`)
- Packages: openai, python-dotenv, pandas, openpyxl, python-docx

Install via conda:

```bash
conda env create -f environment.yml
conda activate office-file-translator
```

## Configuration

Set these environment variables (for an OpenAI-compatible provider, e.g. Mistral-compatible endpoint):

- `MISTRAL_API_KEY_TRANSLATE` — API key used for translation
- `MISTRAL_BASE_URL` — Base URL of the API endpoint (e.g., https://api.mistral.ai or your proxy)

Create a `.env` file in the repo root (recommended):

```
MISTRAL_API_KEY_TRANSLATE=your_api_key_here
MISTRAL_BASE_URL=https://your-base-url.example
```

## Data layout

Place input files in `./data/`.

- Excel example: set `excel_filename` in `a_translate_excel_sheet.ipynb` to your file (e.g., `example.xlsx`). A backup is written alongside, and the original file is updated in place.
- Word example: set `word_file` in `b_translate_word.ipynb` to the input (e.g., `example.docx`). The output will be saved next to it as `*_translated.docx`.

If you plan to publish this repository, do not commit private documents. Use generic sample files or placeholders instead.

## How it works

- Both notebooks create an `OpenAI` client with the API key and base URL.
- Excel notebook:
  - Iterates through cells, translating strings using `chat.completions`.
  - Maintains `./data/translation_cache.json` keyed by an MD5 of the original text.
  - Preserves workbook formatting via openpyxl and writes back to the same file.
- Word notebook:
  - Translates paragraph text using surrounding context to improve quality.
  - Translates table cells and header/footer paragraphs.
  - Keeps bullet/numbering prefixes when possible and preserves whitespace.

## Usage

Open either notebook in VS Code or Jupyter and run the cells top-to-bottom after setting the variables and `.env`.

## Notes and limitations

- The API model name is set to `mistral-medium-latest`. Adjust as needed for your provider.
- The Word notebook simplifies formatting preservation by replacing paragraph runs with a single translated run. Complex styling may need post-editing.
- The Excel cache grows over time; delete `./data/translation_cache.json` to reset it.