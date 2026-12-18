# Case Study 144 - Invoice Data Extraction and Approval

## Overview

This n8n v2 workflow assists a small business with supplier invoice processing. It monitors Gmail, extracts data from PDF attachments using OCR.space and a Groq AI model, validates invoice details, stores records in Google Sheets, and notifies the finance team of exceptions.

## Project files

- `workflow.json` - Importable n8n workflow containing 15 nodes.
- `Case_Study_144_Report.pdf` - English report with the workflow screenshot, process description, validation rules, and risk controls.

## Prerequisites

- An n8n instance with Gmail, Google Drive, Google Sheets, HTTP Request, Code, and LangChain nodes.
- Gmail, Google Drive, and Google Sheets credentials.
- An OCR.space API key and a Groq API key.

## Setup instructions

1. Open n8n and create a new workflow.
2. Import `workflow.json` using the workflow menu.
3. Connect Gmail to the Gmail Trigger and Notify Finance Approver nodes.
4. Connect Google Drive and select the destination folder for original invoices.
5. Configure the OCR.space API credential and Groq Chat Model credential.
6. Create a Google Sheet with the three tabs below. Select the spreadsheet and corresponding tab in each Google Sheets node.

| Tab | Column headers |
|---|---|
| Invoices | invoice_id, status, supplier_name, invoice_number, order_number, invoice_date, subtotal, total_amount, currency, file_hash, google_drive_link |
| Invoice_Items | item_id, invoice_id, product_code, product_name, quantity, unit_price, line_total |
| Exceptions | invoice_id, status, reasons, supplier_name, invoice_number, order_number, total_amount, sub_total, currency, file_hash, google_drive_link |

7. Verify the finance recipient email address. Update the known invoice numbers, purchase-order records, and approval threshold in Prepare Audit & Rules Config.
8. Run a manual test with an unread email containing an invoice PDF. Verify the archived PDF, extracted JSON, spreadsheet rows, and exception notification.
9. Activate the workflow once the test succeeds.

## Workflow sequence

1. Gmail Trigger receives unread emails with attachments.
2. Split Attachments creates one workflow item per attachment.
3. Filter PDF retains PDF attachments.
4. Prepare Audit & Rules Config calculates a SHA-256 file hash and supplies demo validation rules.
5. Archive PDF to Drive stores the source document. A parallel branch sends the PDF to OCR.space.
6. OCR.space Extract Text converts PDF content to text.
7. Extract Invoice Data with AI uses the Groq model to generate JSON containing supplier details, invoice identifiers, date, subtotal, tax, total, currency, and line items.
8. Parse, Clean, and Validate checks the extracted values and generates exception reasons.
9. Route Exceptions vs Approved sends clean invoices to the Invoices and Invoice_Items tabs. Flagged invoices go to the Exceptions tab, and finance receives an email notification.

## Validation rules

| Check | Configured rule |
|---|---|
| Required fields | Supplier name, invoice number, positive total |
| Arithmetic | Subtotal plus tax equals total within 0.05 |
| Line items | Quantity × unit price equals line total and applicable line totals sum to subtotal |
| Confidence | Below 0.75 requires review |
| Duplicate invoice | Matches INV-2026-0990 or INV-2026-1005 |
| Purchase order | PO-881 expects 11,800 and PO-882 expects 25,000 |
| High value | Total greater than 50,000 requires review |

## Expected test cases

| Test | Expected outcome |
|---|---|
| Clear, balanced invoice | APPROVED_FOR_ACCOUNTING |
| Blurry invoice with low confidence | EXCEPTION_PENDING_APPROVAL |
| Missing required supplier or invoice number | EXCEPTION_PENDING_APPROVAL |
| Invoice number in the configured duplicate list | EXCEPTION_PENDING_APPROVAL |
| Known purchase order with a mismatched total | EXCEPTION_PENDING_APPROVAL |
| Invoice total greater than 50,000 | EXCEPTION_PENDING_APPROVAL |

## Implementation limits

The supplied workflow uses static demonstration purchase records and duplicate invoice numbers. Finance approval is handled manually after the notification. The workflow carries a file hash for traceability, but it does not query historical hashes for duplicates or capture the final human decision. Production use requires maintained purchase and invoice records, stronger required-field validation, and a recorded approval decision. The exported workflow is inactive until connected and tested in the target n8n instance.
