# Onyx – OCR Control Plane

🔗 Live Demo: http://www.ocronyx.com

## Overview
Onyx is a production-grade OCR control plane that processes invoices and receipts into structured, normalized JSON. It sits between OCR providers and downstream systems to ensure consistent, reliable data extraction.

## Problem
Raw OCR APIs return inconsistent, vendor-specific outputs that are difficult to use in real applications. This leads to:
- Fragile parsing logic
- Data inconsistencies
- Increased engineering overhead

## Solution
Onyx standardizes OCR outputs into a canonical schema and provides a reliable processing pipeline from document upload to structured data.

## Key Features
- End-to-end document processing pipeline (upload → OCR → transformation → JSON)
- Canonical schema for invoices and receipts
- Vendor-agnostic architecture (currently integrated with Veryfi)
- Real-time processing (~3s average)
- Reliable data normalization layer

## Tech Stack
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL
- **Integrations:** Veryfi OCR API

## Architecture (High Level)
1. User uploads document
2. Backend sends file to OCR provider (Veryfi)
3. Raw OCR response is transformed into canonical schema
4. Structured JSON is returned to the user

## Example Output
```json
{
  "vendor": "Example Store",
  "total": 45.23,
  "date": "2025-01-10",
  "items": [...]
}
