# Complete Audit Log Reference
## All Audit Types with Messages and Context

---

## 📥 INVOICE PROCESSING

### 1. Invoice Source
- **Performed by:** Supplier / Email Connector / Odoo
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:**
  - Manual: `"Vendor uploaded the invoice"`
  - Email: `"Invoice received via email"`
  - Odoo: `"Invoice received from Odoo"`

---

## 📄 EXTRACTION

### 2. Extraction
- **Performed by:** Extraction Agent
- **Auto Action:** True
- **Record Type:** invoice / purchase_order / goods_receipt_note / sow_msa_contract
- **Remarks:**
  - **Invoice:** `"Extraction Agent completed the data extraction for the Invoice {invoice_number}"`
  - **PO:** `"Purchase Order text extraction completed successfully for the PO number: {po_number}"`
  - **GRN:** `"GRN text extraction completed successfully for the GRN number: {grn_number}"`
  - **SOW/MSA:** `"SOW/MSA contract text extraction completed successfully for SOW/MSA number: {sow_msa_number}"`

### 3. Duplicate Scan Started
- **Performed by:** Extraction Agent
- **Auto Action:** True
- **Record Type:** duplicate_analysis
- **Remarks:** `"Initiating duplicate detection scan for invoice {invoice_number}"`

### 4. Content Matching
- **Performed by:** Extraction Agent
- **Auto Action:** True
- **Record Type:** content_analysis
- **Remarks:** `"Analyzing invoice content for potential duplicates across {count} similar invoices"`

### 5. Potential Duplicate Detection
- **Performed by:** Extraction Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Potential duplicate detected. Invoice {invoice_number} matches existing invoice {existing_invoice} with {similarity}% similarity"`

---

## ✅ BUSINESS LOGIC VALIDATION

### 6. Business Logic Validation
- **Performed by:** Business Logic Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Business rules and validation checks completed successfully"` OR dynamic summary

### 7. Business Rule Validation Completed
- **Performed by:** BusinessRuleEngine
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"{business_rule_validation_summary}"` OR `"Business rule validation completed"`

---

## 🔍 DISCOVERY & MATCHING

### 8. No PO Or GRN Found
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"No PO or GRN could be found for the invoice. Proceeding to SOW/MSA matching as next step in supporting document discovery."`

### 9. PO Found
- **Performed by:** Orchestrator Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice {invoice_number} successfully linked to Purchase Order {po_number}."`
- **Fields:** po_number, file_path

### 10. GR Found
- **Performed by:** Orchestrator Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice {invoice_number} successfully linked to Goods Receipt GR {grn_number}."`
- **Fields:** GRN_number, po_number, file_path

### 11. PO Number Search
- **Performed by:** Matching Agent
- **Auto Action:** True
- **Record Type:** po_extraction
- **Remarks:** `"Searching for PO number in invoice text and metadata"`

### 12. 3-Way Matching Completed
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** matching_agent
- **Remarks:** `"PO, GR, and Invoice have been successfully matched, confirming all quantities and values are consistent."`

---

## 📋 SOW/MSA/CONTRACT MATCHING

### 13. SOW/MSA Already Linked
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice is already linked to SOW/MSA {sow_msa_number}. Skipping SOW/MSA matching."`

### 14. SOW/MSA/Contract Verified
- **Performed by:** DiscoveryService / SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice / validation_success
- **Remarks:** `"Direct SOW match found and validated. Status: Verified. {llm_remarks}"`

### 15. SOW/MSA Failed Direct Match
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:**
  - `"Out of period: Invoice service period start ({invoice_date}) precedes SOW start date ({sow_start_date})."`
  - `"The AI Validator could not establish a direct match between the invoice and SOW/MSA - indicating potential variance in scope, amount, or service period."`
  - Dynamic remarks based on validation failure reason

### 16. SOW/MSA/Contract Invalid
- **Performed by:** DiscoveryService / SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice / validation_error
- **Remarks:** `"Direct SOW match found, but validation failed. Status: Invalid. {llm_remarks}"`

### 17. SOW/MSA Invalid - Escalation
- **Performed by:** Matching Agent
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"Escalating to Vendor for review."`

### 18. SOW/MSA Not Found
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"No SOW/MSA found for the given criteria"`

### 19. NO SOW/MSA/Contract Available
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"No SOWs available for matching against invoice"`

### 20. No Matching SOW/MSA/Contract Found
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"No matching SOW/MSA/contract found"`

### 21. Low Confidence SOW/MSA/Contract
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"SOW/MSA match found but confidence score ({confidence}%) is below threshold. Manual review required."`

### 22. SOW/MSA/Contract Requires Review
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"SOW/MSA validation requires manual review. {reason}"`

---

## 🔁 RECURRING SOW/MSA VALIDATION

### 23. SOW/MSA Recurring Case Detected
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"Invoice identified as a recurring service under SOW/MSA {sow_msa_number}"`

### 24. SOW/MSA Recurring Case Verified
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"SOW/MSA Recurrent validation verified. Invoice marked as verified and SOW consumption has been successfully updated in the balance records."`

### 25. SOW/MSA Non-Recurring Verified
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"SOW/MSA validated for non-recurring/one-time service"`

### 26. SOW Recurrent Validation Failed
- **Performed by:** SOW Recurrent Validator
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"Recurring SOW validation failed. {failure_reason}"`

### 27. SOW Recurrent Validation Failed - Budget Exceeded
- **Performed by:** SOW Recurrent Validator
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"SOW budget exceeded. Current consumption: {current}, Invoice amount: {invoice_amount}, Available: {available}"`

### 28. SOW Recurrent Validation Failed - Line Item Over Budget
- **Performed by:** SOW Recurrent Validator
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"Line item budget exceeded for {item_name}. Consumed: {consumed}, Invoice: {invoice_amount}, Available: {available}"`

### 29. SOW/MSA Budget Exceeded
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"SOW/MSA budget has been exceeded. Total budget: {budget}, Consumed: {consumed}, This invoice: {amount}"`

### 30. SOW Consumption Updated
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"SOW consumption updated. Previous: {previous}, Current: {current}, Remaining: {remaining}"`

---

## 🏷️ AD-HOC DETERMINATION

### 31. Ad-Hoc Determination Start
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoking AI for determining if invoice is an ad-hoc purchase."`

### 32. Ad-Hoc LLM Classification Start
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoking LLM for ad-hoc classification"`

### 33. Ad-Hoc LLM Classification Result
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"LLM returned parsed JSON for ad-hoc classification"`

### 34. Is an Ad-hoc Invoice
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice classified as ad-hoc. Category: {category}, Reasoning: {reasoning}"`

### 35. Not an Ad-hoc Invoice
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice is not an ad-hoc purchase. {reasoning}"`

### 36. Ad-Hoc Determination Error
- **Performed by:** AdHocDeterminationService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Error during ad-hoc determination: {error_message}"`

---

## 👍 APPROVAL PROCESS

### 37. Auto Approval
- **Performed by:** Auto Approval System
- **Auto Action:** True
- **Record Type:** approval_process
- **Remarks:** `"Invoice automatically approved based on matching validation rules and approval policies. All criteria met for auto-approval."`

### 38. Manual Approval
- **Performed by:** Auto Approval System / {Approver Name}
- **Auto Action:** True / False
- **Record Type:** approval_process
- **Remarks:** `"Invoice requires manual approval due to {reason}. Routed to {approver_role} for review."`

### 39. Approved
- **Performed by:** {Approver Name}
- **Auto Action:** False
- **Record Type:** approval_process
- **Remarks:** `"Invoice approved by {approver_name} on {date}"`

### 40. High Value Detection
- **Performed by:** Auto Approval System
- **Auto Action:** True
- **Record Type:** threshold_analysis
- **Remarks:** `"High-value invoice detected. Amount: {amount} exceeds threshold of {threshold}. Routing to senior management approval."`

### 41. Risk Evaluation
- **Performed by:** Auto Approval System
- **Auto Action:** True
- **Record Type:** risk_assessment
- **Remarks:** `"Risk assessment completed. Invoice flagged for management review due to amount significance and compliance requirements."`

### 42. Approval Routing
- **Performed by:** Auto Approval System
- **Auto Action:** True
- **Record Type:** workflow_routing
- **Remarks:** `"Invoice routed to appropriate approval authority based on organizational hierarchy and amount thresholds."`

### 43. Send Email To CFO Approver
- **Performed by:** System
- **Auto Action:** True
- **Record Type:** approval_process
- **Remarks:** `"Approval request email sent to CFO for high-value invoice {invoice_number}"`

---

## 💰 PAYMENT PROCESS

### 44. Prioritization
- **Performed by:** Payment Processing Agent
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"Invoice prioritized for payment. Priority: {priority}, Score: {score}, Reason: {reason}"`

### 45. send_payment
- **Performed by:** Payment Agent
- **Auto Action:** True
- **Record Type:** payment
- **Remarks:** `"Payment initiated for invoice {invoice_number}. Amount: {amount}, Method: {method}"`

### 46. odoo_payment
- **Performed by:** Odoo Connector
- **Auto Action:** True
- **Record Type:** payment
- **Remarks:** `"Payment recorded in Odoo for invoice {invoice_number}"`

---

## 📧 QUERY AGENT & SLA

### 47. Query Received
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** query
- **Remarks:** `"Query received from {sender} regarding invoice {invoice_number}"`

### 48. Query Status Closure
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** query
- **Remarks:** `"Query closed. Resolution: {resolution}"`

### 49. Query Agent Action Closure
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** query
- **Remarks:** `"Query agent action completed and closed"`

### 50. Email Received - Reply
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** email
- **Remarks:** `"Reply received from {sender} via email"`

### 51. Email Sent - [Various Types]
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** email
- **Remarks (by type):**
  - **PO Budget Exceeded:** `"Email sent to vendor: PO budget exceeded for {po_number}"`
  - **Recursive Duplicate:** `"Email sent to vendor: Duplicate invoice detected for {invoice_number}"`
  - **Product Line Item Mismatch:** `"Email sent to vendor: Product line items mismatch between invoice and PO"`
  - **Service Line Item Mismatch:** `"Email sent to vendor: Service line items mismatch between invoice and PO"`
  - **STD PO Price/Total Mismatch:** `"Email sent to vendor: Price or total amount mismatch with PO"`
  - **Service Period Violation:** `"Email sent to vendor: Invoice service period outside SOW/MSA validity"`
  - **Recursive Cumulative Breach:** `"Email sent to vendor: Cumulative invoice amount exceeds PO budget"`

### 52. Escalation
- **Performed by:** SLA Agent
- **Auto Action:** True
- **Record Type:** validation_error / escalation
- **Remarks:** `"SLA breach detected. Invoice {invoice_number} escalated to {escalation_level} for immediate attention."`

### 53. Response Received - SLA Paused
- **Performed by:** SLA Agent
- **Auto Action:** True
- **Record Type:** response_received
- **Remarks:** `"Response received from {party}. SLA timer paused awaiting resolution."`

### 54. SLA Closed - Verification Complete
- **Performed by:** SLA Agent
- **Auto Action:** True
- **Record Type:** sla_closure
- **Remarks:** `"SLA tracking closed. Issue resolved and verified. Total resolution time: {duration}"`

### 55. SLA Agent Tracking Closure
- **Performed by:** SLA Agent
- **Auto Action:** True
- **Record Type:** sla_closure
- **Remarks:** `"SLA agent tracking closed for invoice {invoice_number}"`

---

## 📦 DOCUMENT MANAGEMENT

### 56. Document Upload - System
- **Performed by:** System
- **Auto Action:** True
- **Record Type:** document
- **Remarks:** `"Document uploaded to system: {filename}"`

### 57. Document Verification - Success
- **Performed by:** System
- **Auto Action:** True
- **Record Type:** document
- **Remarks:** `"Document verified successfully: {filename}"`

### 58. PO Source - Manual
- **Performed by:** User
- **Auto Action:** False
- **Record Type:** purchase_order
- **Remarks:** `"Purchase Order manually uploaded by {user}"`

### 59. GR Source - Manual
- **Performed by:** User
- **Auto Action:** False
- **Record Type:** goods_receipt_note
- **Remarks:** `"Goods Receipt Note manually uploaded by {user}"`

### 60. Invoice Source - Manual
- **Performed by:** User
- **Auto Action:** False
- **Record Type:** invoice
- **Remarks:** `"Invoice manually uploaded by {user}"`

---

## 💳 CREDIT/DEBIT NOTES

### 61. Credit Note Applicable
- **Performed by:** Business Rule Engine
- **Auto Action:** True
- **Record Type:** credit_note
- **Remarks:** `"Credit note applicable for invoice {invoice_number}. Amount: {amount}, Reason: {reason}"`

### 62. Credit Note Recorded
- **Performed by:** Business Rule Engine
- **Auto Action:** True
- **Record Type:** credit_note
- **Remarks:** `"Credit note recorded. Reference: {credit_note_number}, Amount: {amount}"`

### 63. Debit Note Recorded
- **Performed by:** Business Rule Engine
- **Auto Action:** True
- **Record Type:** debit_note
- **Remarks:** `"Debit note recorded. Reference: {debit_note_number}, Amount: {amount}"`

### 64. Credit Applied
- **Performed by:** Payment Agent
- **Auto Action:** True
- **Record Type:** credit
- **Remarks:** `"Credit applied to invoice {invoice_number}. Credit amount: {amount}"`

---

## 📊 PO BALANCE & UPDATES

### 65. PO Balance Update
- **Performed by:** Matching Agent
- **Auto Action:** True
- **Record Type:** po_balance_update
- **Remarks:**
  - `"Recursive product partial delivery accepted; pending item quantities reduced."`
  - `"PO balance updated after invoice validation. Remaining budget: {remaining}"`

---

## ⚠️ VALIDATION ERRORS

### 66. Invalid / invalid
- **Performed by:** Matching Agent / Various
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"Validation failed: {failure_reason}"`

### 67. Invoice Validation Failed
- **Performed by:** DiscoveryService
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** `"Invoice validation failed. Reason: {validation_reasoning}"`

### 68. duplicate
- **Performed by:** Validation Agent
- **Auto Action:** True
- **Record Type:** validation_error
- **Remarks:** `"Duplicate invoice detected. Original invoice: {original_invoice_number}"`

### 69. Invalid Query Type
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** error
- **Remarks:** `"Invalid query type received: {query_type}"`

### 70. Processing Error
- **Performed by:** System
- **Auto Action:** True
- **Record Type:** error
- **Remarks:** `"Processing error occurred: {error_message}"`

### 71. Email Skipped - Missing Invoice
- **Performed by:** Query Agent
- **Auto Action:** True
- **Record Type:** email
- **Remarks:** `"Email skipped: No invoice number found in email content"`

---

## 📈 ANALYSIS & TRACKING

### 72. Analysis Started
- **Performed by:** Matching Agent
- **Auto Action:** True
- **Record Type:** document_analysis
- **Remarks:** `"Document analysis initiated for {document_type} {document_number}"`

---

## 🔄 LEGACY/DEPRECATED

### 73. SOW_MSA_failed_direct_match
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** Similar to "SOW/MSA Failed Direct Match"
- **Note:** Legacy format, prefer "SOW/MSA Failed Direct Match"

### 74. SOW_MSA_Requires_Review
- **Performed by:** SOW/MSA Validation Agent
- **Auto Action:** True
- **Record Type:** invoice
- **Remarks:** Similar to "SOW/MSA/Contract Requires Review"
- **Note:** Legacy format, prefer "SOW/MSA/Contract Requires Review"

---

## 📝 NOTES

- **Variables in remarks** (shown in `{brackets}`): These are replaced with actual values when the audit is created
- **Multiple variations**: Some audit types have multiple remark formats depending on context
- **is_auto_action**: Indicates whether this was an automated action (True) or manual user action (False)
- **record_type**: Primary category of the record (invoice, purchase_order, goods_receipt_note, sow_msa_contract, etc.)

---

**Total Audit Types: 84**
**Last Updated:** 2025-12-18
