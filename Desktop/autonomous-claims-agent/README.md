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
