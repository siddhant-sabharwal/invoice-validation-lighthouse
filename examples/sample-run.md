# Invoice Validation Lighthouse | Sample run

This worked example contains the fixture results. A deterministic in-memory check validated the matching outcomes. A separate check recomputed the invoice arithmetic and verified the synthetic GSTIN checksums. This is a reference run on a fixture created for the project, not a blind or production benchmark.

## Stage 1 — Parse

All 12 rows are INR tax invoices for FY 2024–25. Line notation is `item quantity × unit price @ printed GST rate`. The GSTIN column shows the state code only. Bank details are `[BANK REDACTED]` for every row.

| ID | Invoice no. | Date | Vendor | GSTIN | PO / GR | Lines | Net ₹ | CGST ₹ | SGST ₹ | Gross ₹ |
|---|---|---|---|---|---|---|---:|---:|---:|---:|
| I01 | SPS/24-25/041 | 2025-01-06 | V01 Sahyadri Pantry Supply | 27-[REDACTED] | P01 / G01 | RIC25 10 × 1,000 @ 5%, LENT5 4 × 500 @ 5% | 12,000.00 | 300.00 | 300.00 | 12,600.00 |
| I02 | KOP/24-25/084 | 2025-01-07 | V02 Kaveri Office Papers | 29-[REDACTED] | P02 / G02 | COPY 20 × 260 @ 18% | 5,200.00 | 468.00 | 468.00 | 6,136.00 |
| I03 | ALC/24-25/019 | 2025-01-08 | V03 Aravalli Lab Consumables | 24-[REDACTED] | P03 / G03 | CLEAN 30 × 200 @ 12% | 6,000.00 | 360.00 | 360.00 | 6,720.00 |
| I04 | CCS/24-25/056 | 2025-01-09 | V04 Coromandel Cooling Systems | 33-[REDACTED] | P04 / G04 | AC15 2 × 32,000 @ 28% | 64,000.00 | 8,960.00 | 8,960.00 | 81,920.00 |
| I05 | DTS/24-25/062 | 2025-01-10 | V05 Dilli Trade Stationers | 07-[REDACTED] | P05 / G05 | EXBK 50 × 50 @ 12% | 2,500.00 | 150.00 | 150.00 | 2,800.00 |
| I06 | DCW/24-25/114 | 2025-01-13 | V06 Deccan Carton Works | 36-[REDACTED] | P06 / G06 | CTN 120 × 30 @ 18% | 3,600.00 | 324.00 | 324.00 | 4,248.00 |
| I07 | KOP/24-25/084 | 2025-01-07 | V02 Kaveri Office Papers | 29-[REDACTED] | P02 / G02 | COPY 20 × 260 @ 18% | 5,200.00 | 468.00 | 468.00 | 6,136.00 |
| I08 | DIF/24-25/033 | 2025-01-14 | V08 Doab Industrial Fasteners | 09-[REDACTED] | P08 / G08 | BOLT 100 × 12 @ 18%, WASH 100 × 3 @ 18% | 1,500.00 | 135.00 | 135.00 | 1,770.00 |
| I09 | MEC/24-25/078 | 2025-01-15 | V09 Malwa Electrical Components | 06-[REDACTED] | P09 / G09 | MCB 8 × 450 @ 18% | 3,600.00 | 324.00 | 324.00 | 4,248.00 |
| I10 | HHS/24-25/045 | 2025-01-16 | V10 Hooghly Hygiene Supplies | 19-[REDACTED] | P10 / G10 | SOAP 24 × 125 @ 18% | 3,000.00 | 270.00 | 270.00 | 3,540.00 |
| I11 | NSS/24-25/028 | 2025-01-17 | V11 Narmada Safety Stores | 24-[REDACTED] | P11 / G11 | HELM 12 × 375 @ 18% | 4,500.00 | 405.00 | 405.00 | 5,310.00 |
| I12 | KPT/24-25/093 | 2025-01-20 | V12 Konkan Packaging Traders | 27-[REDACTED] | P12 / G12 | TAPE 40 × 75 @ 18% | 3,000.00 | 270.00 | 270.00 | 3,540.00 |

All printed totals recomputed correctly using each invoice's printed rate. The applicable rate is checked separately.

## Stage 2 — Match

Applied the frozen tax reference, zero tolerances, accepted receipt quantities and the supplied authoritative intake sequence. All PO and GR references joined to the stated vendor and items. The fixture GSTINs matched the vendor master.

| ID | PO unit price | PO quantity | Eligible receipt quantity | GST rate | Duplicate check | Bank check |
|---|---|---|---|---|---|---|
| I01 | Matched | Matched | Matched | Matched | Clear | Matched |
| I02 | Matched | Matched | Matched | Matched | Clear | Matched |
| I03 | Matched | Matched | Matched | Mismatch, 12% vs 18% | Clear | Matched |
| I04 | Matched | Matched | Matched | Matched | Clear | Matched |
| I05 | Mismatch, ₹50 vs ₹48 | Matched | Matched | Matched | Clear | Matched |
| I06 | Matched | Within 150 ordered | Mismatch, 120 vs 100 | Matched | Clear | Matched |
| I07 | Skipped | Skipped | Skipped | Skipped | Confirmed duplicate of I02 | Skipped |
| I08 | Matched | Matched | Matched | Matched | Clear | Matched |
| I09 | Matched | Matched | Matched | Matched | Clear | Mismatch against approved master |
| I10 | Matched | Matched | Matched | Matched | Clear | Matched |
| I11 | Matched | Matched | Matched | Matched | Clear | Matched |
| I12 | Matched | Matched | Matched | Matched | Clear | Matched |

I07 repeats the earlier invoice evidence. It was excluded from second-claim reconciliation and consumed no additional receipt quantity.

## Stage 3 — Flag

| ID | Discrepancy | Expected | Observed | Reason and evidence | Confidence |
|---|---|---|---|---|---|
| I03 | Wrong GST rate | 18% | 12% | The `CLEAN` line conflicts with the approved fixture tax reference. At ₹6,000 taxable value, expected GST is ₹1,080 and printed GST is ₹720. | High |
| I05 | Unit price above PO | ₹48.00 | ₹50.00 | `EXBK` exceeds P05 line 10 by ₹2 per unit, or ₹100 before tax across 50 units. | High |
| I06 | Quantity above receipt | At most 100 units | 120 units | P06 allows 150, but G06 line 10 records only 100 accepted. The invoice exceeds the receipt by 20 units. | High |
| I07 | Duplicate invoice number | One claim for the document | Same invoice appears in I02 and I07 | Supplier, financial year, type, number, date, lines, totals, PO, GR and submitted payment reference match the authoritative earlier intake I02. | High |
| I09 | Bank detail change | Approved vendor-master payment reference | A different payment reference | The submitted reference differs from V09's approved record. Independent vendor verification is required. | High |

## Stage 4 — Mask PII

The parse table shows GSTIN state codes while suppressing the embedded PAN and remaining characters. All bank references are redacted. The bank discrepancy reports only the comparison result.

## Stage 5 — Route

| ID | Route | Reason |
|---|---|---|
| I01 | auto-approve | Both lines agree with the PO, receipt, tax reference and vendor master. |
| I02 | auto-approve | Earliest authoritative intake. All required checks matched. |
| I03 | human-review | Confirm the applicable tax treatment and obtain a corrected invoice if required. |
| I04 | auto-approve | Required checks matched, including the 28% fixture rate. |
| I05 | human-review | Resolve the ₹2 unit-price difference with the buyer or obtain a corrected invoice. |
| I06 | human-review | Reconcile the 20-unit shortfall against accepted receipts or obtain a corrected invoice. |
| I07 | reject | Confirmed second intake of I02. |
| I08 | auto-approve | Both lines agree with the PO, receipt, tax reference and vendor master. |
| I09 | human-review | Confirm the change through an established vendor contact and the approved vendor-master process. |
| I10 | auto-approve | All required checks matched. |
| I11 | auto-approve | All required checks matched. |
| I12 | auto-approve | All required checks matched. |

## Stage 6 — Dashboard

| Metric | Result |
|---|---|
| Records processed | 12 |
| Distinct flagged records | 5 |
| Route counts | 7 auto-approve, 4 human-review, 1 reject |
| Approval rate | 7 ÷ 12 = 58.3% |
| Top failure reason | Five-way tie at one each: GST rate, unit price, receipt quantity, duplicate, bank change |
| Assumed manual baseline | 12 × 4.0 = 48.0 minutes |
| Estimated AP time with agent | 7 × 0.5 minutes verification + 5 × 3.0 minutes exception handling = 18.5 minutes |
| Estimated time saved | 48.0 − 18.5 = 29.5 minutes per batch, approximately 61.5% |

## Evaluation

| Measure | Result |
|---|---:|
| Planted discrepancies | 5 |
| Caught with the correct ID and reason | 5 |
| Missed discrepancies | 0 |
| False-positive flags | 0 |
| Discrepancy precision and recall on this fixture | 100% each |
| Assumed manual AP handling per invoice | 4.00 minutes |
| Estimated AP handling per invoice with agent | 1.54 minutes |
| Estimated AP time saved per invoice | 2.46 minutes |
| Measured in-memory matching time per invoice | Approximately 0.0017 ms |

The in-memory timing comes from 4,000 iterations of the 12-record batch, with 82 ms total after warm-up. It covers matching structured records and excludes file reading, OCR, assistant turnaround, network calls and human handling. It is separate from the estimated AP savings.
