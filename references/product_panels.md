# Product-Specific Order Panels

Reference for HL7 ORM^O01 lab order generation. Each product type requires
a different test panel. Use the correct table when building OBR/OBX segments
for a given HSC product.

> **NMDP — do not reorder**: Tests already performed and documented by the
> sending registry (NMDP, World Marrow Donor Association, etc.). Results arrive
> pre-populated in the NMDP product documentation. Do not issue a duplicate
> lab order — import the result via ORU^R01 directly.

---

## PBSC — Peripheral Blood Stem Cells

Mobilized with G-CSF; collected by apheresis.

| Test | LOINC | Notes |
|------|-------|-------|
| CD34+ cell count | 18207-3 | Primary engraftment predictor |
| CD3+ T-cell count | 8122-4 | — |
| ABO blood group | 883-9 | Required for compatibility |
| Rh factor | 10331-7 | Required for compatibility |
| WBC (white blood cell count) | 6690-2 | — |
| Sterility (bacterial/fungal) | 600-7 | Must be negative before release |
| CMV IgG | 13949-3 | NMDP — do not reorder |
| HIV-1/2 antibody | 7917-8 | NMDP — do not reorder |
| HBsAg (Hepatitis B surface antigen) | 5196-1 | NMDP — do not reorder |
| HCV antibody | 16128-1 | NMDP — do not reorder |
| HTLV-I/II antibody | 31201-7 | NMDP — do not reorder |
| Syphilis (RPR/VDRL) | 20507-0 | NMDP — do not reorder |

---

## BM — Bone Marrow

Collected by posterior iliac crest harvest under general or regional anesthesia.

| Test | LOINC | Notes |
|------|-------|-------|
| CD34+ cell count | 18207-3 | Primary engraftment predictor |
| ABO blood group | 883-9 | Required for compatibility |
| Rh factor | 10331-7 | Required for compatibility |
| WBC (white blood cell count) | 6690-2 | — |
| Sterility (bacterial/fungal) | 600-7 | Must be negative before release |
| CMV IgG | 13949-3 | NMDP — do not reorder |
| HIV-1/2 antibody | 7917-8 | NMDP — do not reorder |
| HBsAg (Hepatitis B surface antigen) | 5196-1 | NMDP — do not reorder |
| HCV antibody | 16128-1 | NMDP — do not reorder |
| HTLV-I/II antibody | 31201-7 | NMDP — do not reorder |
| Syphilis (RPR/VDRL) | 20507-0 | NMDP — do not reorder |

> **Note:** BM collections do not include CD3+ T-cell counts by default
> unless T-cell depletion is planned. Order separately if required by
> the treatment protocol.

---

## CB — Cord Blood

Collected from umbilical cord blood at birth; cryopreserved in public or
private banks.

| Test | LOINC | Notes |
|------|-------|-------|
| CD34+ cell count | 18207-3 | Primary engraftment predictor |
| ABO blood group | 883-9 | Required for compatibility |
| Rh factor | 10331-7 | Required for compatibility |
| WBC (white blood cell count) | 6690-2 | — |
| Sterility (bacterial/fungal) | 600-7 | Must be negative before release |
| HbF (fetal hemoglobin) | 4576-5 | CB-specific; confirms fetal origin |
| TNC (total nucleated cell count) | 26498-6 | CB-specific; determines dose adequacy |
| Unit volume (mL) | 20612-7 | CB-specific; recorded at collection |
| CMV IgG | 13949-3 | NMDP — do not reorder |
| HIV-1/2 antibody | 7917-8 | NMDP — do not reorder |
| HBsAg (Hepatitis B surface antigen) | 5196-1 | NMDP — do not reorder |
| HCV antibody | 16128-1 | NMDP — do not reorder |
| HTLV-I/II antibody | 31201-7 | NMDP — do not reorder |
| Syphilis (RPR/VDRL) | 20507-0 | NMDP — do not reorder |

> **Note:** For CB units, TNC and unit volume are the primary dose adequacy
> metrics used at LSU. Minimum TNC thresholds are defined in the transplant
> protocol. Always verify against the cryopreservation record.

---

## Selecting the Correct Panel

When building an ORM^O01 message, select the panel based on the product
type encoded in the DIN (ISBT-128 product code, positions 6–10):

| ISBT-128 Product Code | Product Type |
|-----------------------|-------------|
| E0178 | PBSC (mobilized, apheresis) |
| E0182 | Bone Marrow |
| E0192 | Cord Blood |

If the product code is unknown or absent, default to the PBSC panel and
flag for manual review.
