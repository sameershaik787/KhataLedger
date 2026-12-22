# KhataLedger

**Structured GST purchase-invoice reconciliation with deterministic validation and mandatory human approval**

---

> [!IMPORTANT]
> **Current Repository Stage: Phase 1 (Discovery, Messy Data & Baseline Evaluation)**
> This repository documents an **FDE-style project** modeled as a **simulated customer engagement** for a Chartered Accountant (CA) office workflow. Application code, UI, deployment configs, and CI workflows are intentionally kept out of this initial Phase 1 commit.

**KhataLedger** helps Chartered Accountant offices and accounting teams convert messy supplier purchase invoices into audit-ready GST ledgers. It extracts structured invoice fields, repairs common OCR errors in GSTINs, reconciles tax arithmetic, and keeps **human reviewer approval mandatory** before exporting to Tally Prime XML, CSV, or Google Sheets.

---

## 1. Problem Statement

Mid-size CA practices process dozens to hundreds of supplier purchase bills every month across email, WhatsApp, and scanned PDFs. Manual transcription breaks down in four ways:

| Challenge | What Happens in Practice |
| :--- | :--- |
| **Messy, inconsistent formats** | Bills mix date formats (`12 Nov 2026`, `18/11/26`, `04-12-2026`), Indian rupee formatting (`Rs. 1,24,500.00/-`), OCR swaps (`O` vs `0`, `I` vs `1`), and nonstandard tax labels. |
| **Silent compliance errors** | Invalid GSTIN checksums, missing HSN codes, and duplicate invoice numbers slip into spreadsheets unnoticed until GSTR-2B/3B reconciliation. |
| **High-stakes financial risk** | Unverified CGST/SGST vs IGST splits or arithmetic mismatches cause input tax credit (ITC) errors and filing penalties. |
| **Data privacy exposure** | Supplier bills contain phone numbers, emails, PANs, and bank account details that must never leak into application logs or public demos. |

---

## 2. Proposed Solution & Workflow

Every purchase invoice passes through a verifiable, human-controlled reconciliation pipeline before it can enter accounting books:

```mermaid
flowchart LR
    A["Messy GST Invoice"] --> B["Ingest Text / Upload"]
    B --> C["Structured Extraction"]
    C --> D["GSTIN Mod-36 Check and OCR Repair"]
    D --> E["Tax Math and Duplicate Check"]
    E --> F{"Flags or Low Confidence?"}
    F -- "Yes" --> G["Human Review Queue"]
    F -- "No" --> H["Ready for Approval"]
    G --> I["Reviewer Edit and Approve"]
    H --> I
    I --> J["Export: Tally XML, CSV, Google Sheets"]
    I --> K["Audit Log and Telemetry"]
```

- **Flagged or low-confidence bills** route straight to a human reviewer with explicit discrepancy notes.
- **Unapproved or unreconciled invoices** are blocked from export (`HTTP 409`) so no broken voucher reaches Tally or Google Sheets.
- **Every extraction call** logs prompt version, token usage, latency, estimated cost, and error status with personal data masked.

---

## 3. Why This Approach

| Approach | Strength | Why It Falls Short Alone |
| :--- | :--- | :--- |
| **Manual data entry** | Human judgment on unusual bills | Slow, repetitive, and prone to GSTIN/amount typos |
| **Naive regex / templates** | Fast on identical layouts | Breaks on OCR typos, mixed dates, and supplier format drift |
| **Blind AI automation** | Handles unstructured text well | Unsafe for GST filing when tax math or GSTINs are hallucinated |
| **Structured AI + Deterministic Checks + Human Gate** *(chosen)* | Handles messy inputs safely | Verifies checksums and arithmetic in code, requires sign-off before export |

### Core Design Principles

1. **Deterministic verification:** Mod-36 GSTIN checksums, state codes, date normalization, and tax reconciliation run in code rather than trusting model output alone.
2. **Human-in-the-loop safety:** Extraction can prepare and flag vouchers, never auto-export them to statutory registers.
3. **Evaluation-first iteration:** A labeled messy dataset scores every prompt and parser revision before changes are accepted.
4. **Privacy by design:** Emails, phone numbers, PAN, Aadhaar-like sequences, bank accounts, and API keys are masked before logging.

---

## 4. Planned Next Phases

| Phase | Focus |
| :--- | :--- |
| **Phase 1** *(Current)* | Problem discovery, 16/16 scorecard, 60-case messy dataset, and `v1` baseline evaluation. |
| **Phase 2** | End-to-end extraction pipeline, auth & RBAC, human approval gate, Tally XML/CSV & Google Sheets integrations, Docker, CI, and live observability. |
| **Phase 3** | Reviewer feedback loop, prompt refinement (`v2` to `v3`), regression benchmarks, measured impact report, and handover documentation. |

---

## 5. Ground Rules & Disclosure

- **Project framing:** Listed under **Projects** as an **FDE-style** simulated customer engagement, not as a job title.
- **Synthetic data only:** All vendor names, GSTINs, invoices, and user accounts are fictional fixtures containing zero real personal, financial, or client data.
- **Measured metrics only:** Every number reported in this repository comes directly from reproducible evaluation scripts and logs.
- **Security hygiene:** No secrets, `.env` files, API keys, credentials, or local databases are committed to Git.
