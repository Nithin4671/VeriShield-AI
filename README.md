# VeriShield AI - Identity & Document Verification

VeriShield AI screens identity documents for fraud. It extracts document
fields with OCR, validates them, checks the document for tampering, and
matches the document photo against a live selfie.

## Features

- OCR text extraction with Tesseract and OpenCV image preprocessing
- Document field extraction and validation (type, number, name, dates)
- Document tampering / forensics checks
- Face detection and matching with YuNet + SFace ONNX models
  (cosine-similarity thresholding)
- OTP phone-verification flow
- FastAPI backend with a simple web frontend
- Docker support for deployment

## Tech Stack

- Backend: Python, FastAPI, Pydantic, Uvicorn
- Computer vision: OpenCV, Tesseract OCR (pytesseract)
- Models: YuNet face detection, SFace face recognition (ONNX)
- Frontend: HTML, CSS, JavaScript
- Deployment: Docker

## Project Structure

```
VeriShield-AI/
|-- backend/
|   |-- main.py              # FastAPI app and endpoints
|   |-- ocr.py               # Tesseract OCR pipeline
|   |-- validator.py         # Field extraction and validation
|   |-- tampering.py         # Document tampering detection
|   |-- face_verification.py # Face detection
|   |-- face_matching.py     # YuNet/SFace face matching
|   `-- otp.py               # OTP verification
|-- frontend/
|   `-- index.html
|-- models/                  # ONNX model files
|-- Dockerfile
`-- requirements.txt
```

## How to Run

With Docker:

```bash
docker build -t verishield-ai .
docker run -p 8000:8000 verishield-ai
```

Or locally (requires Tesseract OCR installed on your system):

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Then open http://127.0.0.1:8000/app

Uploaded documents and selfies are stored locally in `uploads/` during
analysis and are excluded from version control via `.gitignore`.

## Author

Nithin R
