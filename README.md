# Open research-peptide reference and lab-verification dataset

**Open research-peptide reference and lab-verification dataset** (CC BY 4.0). Reference data for analytical work: sequences,
computed masses, and how independent testing labs let you verify a certificate. Maintained by Vitality Chems
(https://vitalitychems.com). For research use only; not for human or veterinary use. Cite via the Zenodo concept DOI.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24564780.svg)](https://doi.org/10.5281/zenodo.24564780)

## Documentation and archives

- Human-readable COA data page: https://vitalitychems.com/coa-data
- Testing and verification overview: https://vitalitychems.com/testing
- Machine-readable lot-report JSON (source for `data/lot-reports.*`): https://vitalitychems.com/coa-data.json
- Zenodo concept DOI (preferred citation, version-agnostic): [10.5281/zenodo.24564779](https://doi.org/10.5281/zenodo.24564779)
- Zenodo version DOI (this snapshot): [10.5281/zenodo.24564780](https://doi.org/10.5281/zenodo.24564780)
- Zenodo record: https://zenodo.org/records/24564780
- Hugging Face mirror: https://huggingface.co/datasets/vitalitychems/open-peptide-coa-dataset

Vitality Chems is a Chicago, Illinois, USA private labeler of research-use-only laboratory materials. The lot reports below were
ordered by our private-label manufacturing partner, not by Vitality Chems, unless a row says otherwise.

## Files

| File | Rows | What it is |
|---|---:|---|
| `data/lot-reports.csv` / `data/lot-reports.json` | 6 | Metadata from the laboratory reports Vitality Chems publishes for its lots: lot or sample ID, laboratory, accession number, report date, method, purity and measured quantity **as printed**, and the per-lot page on vitalitychems.com. Copied from https://vitalitychems.com/coa-data.json (source last updated 2026-06-01; retrieved 2026-11-26). Human-readable table: https://vitalitychems.com/coa-data. |
| `data/testing-labs.csv` / `data/testing-labs.json` | 9 | How to confirm a certificate of analysis with each issuing laboratory's own public lookup (lookup URL, key to enter, steps). Copied from https://vitalitychems.com/peptide-testing-labs.json (checked 2026-11-12). Does not rate labs; no lab endorses the publisher. |
| `data/peptide-reference-data.csv` | 33 | PubChem-verified identifiers: name, synonyms, PubChem CID, CAS, molecular formula, average molecular weight, one-letter sequence and length. Retrieved from PubChem PUG REST/PUG View on 2026-11-19. |

## Read this before using the lot reports

- Figures are as printed on each laboratory report and apply only to the tested sample of that lot. They are not a claim about any other material.
- **None of the six reports is currently confirmable in the laboratory's public lookup.** `lab_verify_url` is empty and `lab_status`
  is "lab confirmation pending" for five rows. For one row the lab confirmed authenticity by email (2026-11-01); that is noted in `lab_status`.
- All six reports were issued to our private-label manufacturing partner (`issued_to`), with `report_source` = `supplier-batch`.
- Three rows have no unique batch ID: the report identifies the sample only by a cap color or not at all (`lot_is_traceable` = false).
- All reports use HPLC-UV/VIS. None includes a mass-spectrometry identity result, endotoxin, sterility, or heavy-metals result.
- Certificate images are not included (`certificate_image` is empty in the source).
- Per-lot pages: `https://vitalitychems.com/verify/<lot>`. Human-readable table: https://vitalitychems.com/coa-data. Overview: https://vitalitychems.com/testing.

## Lot-report fields

`product`, `product_url`, `compound_slug`, `vial_label`, `lot`, `lot_is_traceable`, `lot_page`, `laboratory`, `report_source`,
`issued_to`, `lab_accession`, `lab_lookup`, `lab_verify_url`, `lab_status`, `reported_on` (ISO 8601), `methods`,
`identity_by_mass_spec`, `reported_purity`, `measured_quantity`, `endotoxin_reported`, `sterility_reported`,
`heavy_metals_reported`, `certificate_image`. Full descriptions are in the `fields` array of `data/lot-reports.json`.

## Reference-data notes

Every value in `data/peptide-reference-data.csv` came from PubChem (National Library of Medicine); a field is filled only when PubChem
returned it. In the one-letter sequence, `X` marks a non-standard or modified residue; terminal modifications, disulfides and side
chains are often omitted from that field. Five rows have no PubChem sequence. Cite chemical values to PubChem.

## Scope

Laboratory identification and documentation only. Not a drug, food, or cosmetic. No dosing, administration, medical, or benefit
information, and no prices.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`. Attribution: "Vitality Chems, Open research-peptide
reference and lab-verification dataset, Zenodo, https://doi.org/10.5281/zenodo.24564779".

Contact: hello@vitalitychems.com
