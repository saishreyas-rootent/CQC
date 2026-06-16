# CAD Drawing Analyzer

AI-powered CAD drawing analysis using Gemini Vision.

## Features
- OCR on engineering drawings (PDF, JPG, PNG)
- GDT detection (runout, flatness, position, etc.)
- ISO 2768 tolerance application
- Manufacturing requirements analysis
- Go/No-Go gauge identification
- **Page splitting** for multi-page PDFs

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Set API key
echo "GEMINI_API_KEY=your_key_here" > .env

# Run server
python -m uvicorn cad_analyzer.api.server:app --port 8000
```

## API

### Analyze Drawing
```bash
curl -X POST "http://localhost:8000/analyze" \
  -F "file=@drawing.pdf"
```

### Response includes
- `drawing_info` - Title, number, material, scale
- `standards_identified` - ISO, DIN, ASME standards
- `dimensions_with_tolerances` - All dimensions with fits
- `gdts_identified` - GDT symbols (critical)
- `manufacturing_requirements` - Special processes
- `gauge_requirements` - Go/No-Go gauge needs
- `technical_report` - Human-readable analysis

## Project Structure
```
├── cad_analyzer/
│   ├── api/server.py      # FastAPI endpoints
│   └── core/analyzer.py   # Gemini analysis + page splitting
├── .env                   # API key
├── requirements.txt
└── tests/
```
