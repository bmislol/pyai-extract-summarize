# PyAI Extract & Summarize

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![License](https://img.shields.io/badge/License-MIT-green)

**PyAI Extract & Summarize** provides a unified command-line interface to extract and summarize content from files like PDFs, images, spreadsheets, and CSVs.  
It combines Python utilities with AI models powered by the **OpenAI API**, helping you quickly turn raw documents into clear, usable insights.

This repository is powered by: [Py.ai](https://py.ai)

---

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Tools](#tools)
- [Contributing](#contributing)
- [License](#license)
- [Links](#links)

---
## Installation

Clone this repository:

```bash
git clone git@github.com:cedsic/pyai-extract-summarize.git
cd py_ai
```

Create a virtual environment and install dependencies:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -e .
```

Some tools require OpenAI API access. Create a `.env` file in the root and add your API key:

```
OPENAI_API_KEY=your_api_key_here
```

For image OCR, make sure Tesseract is installed:  

- Ubuntu/Debian:
```bash
sudo apt update
sudo apt install tesseract-ocr
```

- MacOS:
```bash
brew install tesseract
```

- Windows:  
Download and install from [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) and add it to your PATH.

## Usage

Access all tools through the unified CLI:  
```bash
py-ai --help
```
The CLI provides two main commands:  
- `extract`: Extract raw text or data from a file.
- `summarize`: Extract and then summarize content using AI.  

Example usage:  
```bash
py-ai extract /path/to/file.pdf
py-ai summarize /path/to/file.xlsx --max-chars 800
```


## Tools

### PDF Tools

1) **Extract text from a PDF**  
  <u>Description:</u> Extracts plain text from PDFs.  
  <u>CLI:</u>
    ```bash
    py-ai extract /path/to/file.pdf
    ```

2) **Summarize a PDF using AI**  
  <u>Description:</u> Summarizes PDFs using AI models (We are using the OpenAI API). Useful for quickly understanding long documents.  
  <u>CLI:</u>
    ```bash
    py-ai summarize /path/to/file.pdf --max-chars 800
    ```

### Image Tools

1) **Extract text from an image**  
  <u>Description:</u> Extracts plain text from images using Python (OpenCV + pytesseract). Useful for scanned documents, screenshots, or any image containing text.  
  <u>CLI:</u>
    ```bash
    py-ai extract /path/to/file.png
    ```

2) **Summarize an image using AI**  
  <u>Description:</u> First extracts text from an image, then summarizes it using AI models (OpenAI API). Ideal for quickly understanding text-heavy images.  
  <u>CLI:</u>
    ```bash
    py-ai summarize /path/to/file.png --max-chars 800
    ```

### XLSX/CSV Tools

1) **Extract text from an XLSX or CSV file**  
  <u>Description:</u> Extracts plain text from spreadsheets (XLSX or CSV). It combines all cell values into a readable format.  
  <u>CLI:</u>
    ```bash
    py-ai extract /path/to/file.xlsx
    py-ai extract /path/to/file.csv
    ```

2) **Summarize an XLSX or CSV using AI**  
  <u>Description:</u> Summarizes the contents of XLSX or CSV files using AI models (OpenAI API). Great for generating quick overviews of large datasets or reports.  
  <u>CLI:</u>
    ```bash
    py-ai summarize /path/to/file.xlsx --max-chars 800
    py-ai summarize /path/to/file.csv --max-chars 800
    ```

## Contributing

We welcome contributions! See [Contributing](https://github.com/cedsic/pyai-extract-summarize?tab=contributing-ov-file) for guidelines.

If you find issues or have suggestions, you can [contact us](https://py.ai/contact-us/).

## License

This project is licensed under the MIT License.


## Links

This repository is powered by: [Py.ai](https://py.ai)
