# Autonomous Insurance Claims Processing Agent

## Overview
This project implements a lightweight autonomous agent that processes
FNOL (First Notice of Loss) documents and automatically routes insurance
claims to the correct workflow.

The agent extracts structured information from FNOL documents, validates
mandatory fields, applies business rules, and provides an explainable
routing decision in JSON format.

---

## Problem Statement
Build a lightweight agent that:
- Extracts key fields from FNOL documents (PDF/TXT)
- Identifies missing or inconsistent fields
- Classifies and routes claims to the correct workflow
- Provides a short explanation for the routing decision

---

## Supported FNOL Formats
- TXT
- PDF

Dummy FNOL documents are provided in the `data/` directory.

---

## Fields Extracted

### Policy Information
- Policy Number
- Policyholder Name
- Effective Dates

### Incident Information
- Incident Date
- Incident Time
- Location
- Description

### Involved Parties
- Claimant
- Third Parties
- Contact Details

### Asset Details
- Asset Type
- Asset ID
- Estimated Damage

### Other Mandatory Fields
- Claim Type
- Attachments
- Initial Estimate

---

## Routing Rules

The agent routes claims using the following deterministic business rules:

- **Fast-track**
  - If estimated damage < ₹25,000

- **Manual Review**
  - If any mandatory field is missing

- **Investigation Flag**
  - If description contains keywords such as:
    - fraud
    - inconsistent
    - staged

- **Specialist Queue**
  - If claim type is injury

If none of the above conditions apply, the claim is routed to
**Standard Processing**.

---

## Output Format

```json
{
  "extractedFields": {},
  "missingFields": [],
  "recommendedRoute": "",
  "reasoning": ""
}

## Sample Output

  {
  "extractedFields": {
    "policy_number": "POL12345",
    "policyholder_name": "Ramesh Kumar",
    "incident_date": "12-12-2024",
    "location": "Hyderabad",
    "description": "Minor accident, no injuries reported.",
    "estimated_damage": "18000",
    "claim_type": "vehicle",
    "attachments": "photos",
    "initial_estimate": "18000"
  },
  "missingFields": [],
  "recommendedRoute": "Fast-track",
  "reasoning": "Estimated damage below threshold"
}

# Tech Stack

Language: Python 3
Libraries:
    pdfplumber – PDF text extraction
    re (regex) – Field extraction
    json – Structured output

The routing engine is rule-based to ensure explainability and auditability,
which is critical in insurance systems.


# Project Structure

autonomous-claims-agent/
├── data/
│   └── fnol_sample.txt
├── src/
│   ├── main.py
│   ├── text_extractor.py
│   ├── field_extractor.py
│   ├── validator.py
│   └── router.py
├── output/
│   └── result.json
├── README.md
└── requirements.txt

## How to Run

Step 1: Install Dependencies
   pip install -r requirements.txt

Step 2: Run the Application
   cd src
   python main.py ../data/fnol_sample.txt

Step 3: View Results

  JSON output is printed to the terminal
  Result file is saved at:  output/result.json

