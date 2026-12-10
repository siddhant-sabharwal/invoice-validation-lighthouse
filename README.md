# Invoice Validation Lighthouse

An AI-assisted accounts payable agent for three-way matching of Indian vendor invoices against purchase orders and goods receipts.
It flags discrepancies, masks sensitive identifiers, recommends a route and reports batch performance against a manual baseline.

## Why it exists

The project mirrors the invoice-validation use case in Searce's **AI Outcome Engineering** practice. The aim is to reduce the time AP teams spend checking invoices while keeping decisions traceable to the underlying documents.

The operating principle is **"Outcomes baselined before, verified after."** Measure manual handling time on a representative batch before introducing the agent. After rollout, measure the same workflow again, including review and duplicate disposition time, and verify that exception detection holds up.

## Files

| File | Purpose |
|---|---|
| `system-prompt.txt` | Six-stage matching, masking, routing and reporting instructions |
| `rules.txt` | Indian GST and identifier rules, duplicate checks and bank-change controls |
| `test-data.md` | Twelve synthetic invoices with purchase orders, goods receipts and an approved vendor master |
| `examples/sample-run.md` | Worked output and evaluation. Contains spoilers for the fixture. |
| `.gitignore` | Python caches, environments, build files and local scratch data |

## How to run it

1. Open a web-enabled assistant. Set `system-prompt.txt` as its instructions, or paste it as the first chat message.
2. Attach or paste `rules.txt`.
3. For a blind run, copy the input section of `test-data.md` through `END AGENT INPUT`. Keep the encoded answer key and the worked example out of the assistant's context.
4. Send the sample input below. Review the six stages, then compare the results with the answer key.
5. Keep the run local to the assistant. The route labels are recommendations for an AP operator or a separately configured AP system.

No Python installation or API key is required to run the prompt workflow in a web-enabled assistant.

## Sample input

```text
Reconcile all 12 intake records using the attached invoice, PO, goods-receipt and approved vendor-master data. Use the fixture's tax reference. Produce all six stages.

For the dashboard, assume manual handling takes 4.0 minutes per invoice. Assume 0.5 minutes of AP verification per auto-approved invoice and 3.0 minutes of AP handling per flagged invoice. Label these figures as estimates.
```

## Sample output

```text
Stage 5 — Route
7 auto-approve | 4 human-review | 1 reject

Stage 6 — Dashboard
12 processed | 5 flagged | 58.3% approval rate
Top failure reason: five-way tie at one invoice each
Estimated AP time saved: 29.5 minutes per batch against a 48.0-minute manual baseline
```

## Limits

- The fixture uses clean text, fictional vendors, synthetic GSTINs and tokenised bank details. Results on production PDFs, OCR output and supplier records need a separate evaluation.
- Fixture GST rates are fixed test inputs. For live work, use the applicable official notification and its effective date.
- The sample checks record consistency. GST registration, bank ownership, vendor identity and input tax credit eligibility require their own evidence.
- An assistant's masking applies to its output. Use approved systems and pre-tokenised bank details when handling real invoices.
- The sample evaluation covers 12 records and five planted discrepancies. The savings estimate uses assumed AP handling times. Production savings require a measured before-and-after comparison.
