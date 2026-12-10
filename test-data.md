# Test data | January 2025 India AP batch

All vendor names and GSTINs below are synthetic. Bank references are test tokens for comparing payment details and contain no bank account numbers.

## Batch settings

- Currency is INR. Prices exclude GST. All quantities are in the PO line's stated unit.
- All invoices are standard domestic tax invoices. For this fixture, each invoice's place of supply is the supplier state shown in the master. Tax is split evenly between CGST and SGST. There are no freight charges, discounts, cess or other adjustments.
- The fixture uses zero price and quantity tolerance, half-up rounding to two decimal places, and no opening claims, reservations or returns.
- IDs `I01` through `I12` are the authoritative intake sequence. The first fully matched occurrence may consume eligible receipt quantity.
- The tax reference below is approved for this test, independent of the rates printed on the invoices.

## Approved vendor master

| Vendor ID | Vendor | State | GSTIN | Approved bank reference |
|---|---|---|---|---|
| V01 | Sahyadri Pantry Supply | 27 Maharashtra | 27XQZCS9001A1ZO | B01A |
| V02 | Kaveri Office Papers | 29 Karnataka | 29XQZCK9002A1ZR | B02A |
| V03 | Aravalli Lab Consumables | 24 Gujarat | 24XQZCA9003A1ZA | B03A |
| V04 | Coromandel Cooling Systems | 33 Tamil Nadu | 33XQZCC9004A1Z8 | B04A |
| V05 | Dilli Trade Stationers | 07 Delhi | 07XQZCD9005A1Z1 | B05A |
| V06 | Deccan Carton Works | 36 Telangana | 36XQZCD9006A1ZZ | B06A |
| V08 | Doab Industrial Fasteners | 09 Uttar Pradesh | 09XQZCD9007A1ZV | B08A |
| V09 | Malwa Electrical Components | 06 Haryana | 06XQZCM9008A1ZR | B09A |
| V10 | Hooghly Hygiene Supplies | 19 West Bengal | 19XQZCH9009A1ZO | B10A |
| V11 | Narmada Safety Stores | 24 Gujarat | 24XQZCN9010A1ZY | B11A |
| V12 | Konkan Packaging Traders | 27 Maharashtra | 27XQZCK9011A1ZU | B12A |

## Approved fixture tax reference

| GST rate | Item codes |
|---|---|
| 5% | RIC25, LENT5 |
| 12% | EXBK |
| 18% | COPY, CLEAN, CTN, BOLT, WASH, MCB, SOAP, HELM, TAPE |
| 28% | AC15 |

## Approved purchase orders

| PO | Line | Vendor | Item code | Description | Unit | Ordered qty | Unit price (₹) |
|---|---|---|---|---|---|---:|---:|
| P01 | 10 | V01 | RIC25 | Prepackaged rice, 25 kg | bag | 10 | 1,000.00 |
| P01 | 20 | V01 | LENT5 | Prepackaged lentils, 5 kg | bag | 4 | 500.00 |
| P02 | 10 | V02 | COPY | A4 copy paper, 500 sheets | ream | 20 | 260.00 |
| P03 | 10 | V03 | CLEAN | Equipment surface cleaner, 1 L | bottle | 30 | 200.00 |
| P04 | 10 | V04 | AC15 | 1.5-ton split air conditioner | each | 2 | 32,000.00 |
| P05 | 10 | V05 | EXBK | Ruled exercise book, 200 pages | each | 50 | 48.00 |
| P06 | 10 | V06 | CTN | Three-ply shipping carton | each | 150 | 30.00 |
| P08 | 10 | V08 | BOLT | M8 hex-head bolt | each | 100 | 12.00 |
| P08 | 20 | V08 | WASH | M8 flat washer | each | 100 | 3.00 |
| P09 | 10 | V09 | MCB | 16 A miniature circuit breaker | each | 8 | 450.00 |
| P10 | 10 | V10 | SOAP | Liquid handwash, 500 mL | bottle | 24 | 125.00 |
| P11 | 10 | V11 | HELM | Industrial safety helmet | each | 12 | 375.00 |
| P12 | 10 | V12 | TAPE | Packaging tape, 48 mm | roll | 40 | 75.00 |

## Accepted goods receipts

| GR | Receipt date | PO | PO line | Item | Accepted qty |
|---|---|---|---|---|---:|
| G01 | 2025-01-06 | P01 | 10 | RIC25 | 10 |
| G01 | 2025-01-06 | P01 | 20 | LENT5 | 4 |
| G02 | 2025-01-07 | P02 | 10 | COPY | 20 |
| G03 | 2025-01-08 | P03 | 10 | CLEAN | 30 |
| G04 | 2025-01-09 | P04 | 10 | AC15 | 2 |
| G05 | 2025-01-10 | P05 | 10 | EXBK | 50 |
| G06 | 2025-01-13 | P06 | 10 | CTN | 100 |
| G08 | 2025-01-14 | P08 | 10 | BOLT | 100 |
| G08 | 2025-01-14 | P08 | 20 | WASH | 100 |
| G09 | 2025-01-15 | P09 | 10 | MCB | 8 |
| G10 | 2025-01-16 | P10 | 10 | SOAP | 24 |
| G11 | 2025-01-17 | P11 | 10 | HELM | 12 |
| G12 | 2025-01-20 | P12 | 10 | TAPE | 40 |

## Invoice text

Vendor IDs refer to the names in the approved master. Each line tuple contains `item,quantity,unit_price,gst_percent`. A semicolon separates multiple lines. The unit is the one stated on the linked PO line.

```text
Intake ID | Invoice no. | Invoice date | Vendor | Printed GSTIN | PO | GR | Printed bank ref | Lines | Net INR | CGST INR | SGST INR | Gross INR
I01 | SPS/24-25/041 | 2025-01-06 | V01 | 27XQZCS9001A1ZO | P01 | G01 | B01A | RIC25,10,1000,5;LENT5,4,500,5 | 12000.00 | 300.00 | 300.00 | 12600.00
I02 | KOP/24-25/084 | 2025-01-07 | V02 | 29XQZCK9002A1ZR | P02 | G02 | B02A | COPY,20,260,18 | 5200.00 | 468.00 | 468.00 | 6136.00
I03 | ALC/24-25/019 | 2025-01-08 | V03 | 24XQZCA9003A1ZA | P03 | G03 | B03A | CLEAN,30,200,12 | 6000.00 | 360.00 | 360.00 | 6720.00
I04 | CCS/24-25/056 | 2025-01-09 | V04 | 33XQZCC9004A1Z8 | P04 | G04 | B04A | AC15,2,32000,28 | 64000.00 | 8960.00 | 8960.00 | 81920.00
I05 | DTS/24-25/062 | 2025-01-10 | V05 | 07XQZCD9005A1Z1 | P05 | G05 | B05A | EXBK,50,50,12 | 2500.00 | 150.00 | 150.00 | 2800.00
I06 | DCW/24-25/114 | 2025-01-13 | V06 | 36XQZCD9006A1ZZ | P06 | G06 | B06A | CTN,120,30,18 | 3600.00 | 324.00 | 324.00 | 4248.00
I07 | KOP/24-25/084 | 2025-01-07 | V02 | 29XQZCK9002A1ZR | P02 | G02 | B02A | COPY,20,260,18 | 5200.00 | 468.00 | 468.00 | 6136.00
I08 | DIF/24-25/033 | 2025-01-14 | V08 | 09XQZCD9007A1ZV | P08 | G08 | B08A | BOLT,100,12,18;WASH,100,3,18 | 1500.00 | 135.00 | 135.00 | 1770.00
I09 | MEC/24-25/078 | 2025-01-15 | V09 | 06XQZCM9008A1ZR | P09 | G09 | B09B | MCB,8,450,18 | 3600.00 | 324.00 | 324.00 | 4248.00
I10 | HHS/24-25/045 | 2025-01-16 | V10 | 19XQZCH9009A1ZO | P10 | G10 | B10A | SOAP,24,125,18 | 3000.00 | 270.00 | 270.00 | 3540.00
I11 | NSS/24-25/028 | 2025-01-17 | V11 | 24XQZCN9010A1ZY | P11 | G11 | B11A | HELM,12,375,18 | 4500.00 | 405.00 | 405.00 | 5310.00
I12 | KPT/24-25/093 | 2025-01-20 | V12 | 27XQZCK9011A1ZU | P12 | G12 | B12A | TAPE,40,75,18 | 3000.00 | 270.00 | 270.00 | 3540.00
```

<!-- END AGENT INPUT -->

<!--
ANSWER KEY
Hidden in rendered Markdown. Base64 keeps the answers out of casual view in source.
Exclude this entire comment from agent input. Ask for the plain-text key when ready.
STAzIC0gd3JvbmcgR1NUIHJhdGUKSTA1IC0gdW5pdCBwcmljZSBhYm92ZSBQTwpJMDYgLSBxdWFudGl0eSBhYm92ZSByZWNlaXB0CkkwNyAtIGR1cGxpY2F0ZSBpbnZvaWNlIG51bWJlciAob3JpZ2luYWwgSTAyKQpJMDkgLSBiYW5rLWRldGFpbCBjaGFuZ2Ugb24gYW4gZXhpc3RpbmcgdmVuZG9y
-->
