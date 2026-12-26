# European Semiconductor Atlas

Open, sourced data on Europe's semiconductor supply chain: wafer fabs, back-end
(assembly, test and packaging) sites and equipment makers in the EU-27, the UK,
Switzerland and Norway. Every record carries source URLs and a verification date.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23864138.svg)](https://doi.org/10.5281/zenodo.23864138)

**Latest tagged release: 2026.10.1** · October snapshot verified up to 2026-10-26 · licence
[CC BY 4.0](LICENSE). The working dataset includes the dated corrections below.

> **Added after release 2026.10.1:** the financials layer (`data/european-financials.json` and `.csv`, 2026-12-25) is on `main` and not yet part of a tagged release or of the Zenodo record.

Interactive map, searchable list and write-ups:
[richard-stahl.at/atlas/map/](https://richard-stahl.at/atlas/map/)

## Contents

| File | Records | What it is |
|---|---|---|
| `data/european-fabs.geojson` | 128 fab records at 101 operator campuses | Chip fabs, research and pilot lines, and wafer plants, with status, process, ownership, funding and capacity |
| `data/european-fabs.csv` | 128 | The fab layer as a flat table |
| `data/european-backend.geojson` | 44 sites | Assembly, test and packaging: captive plants, merchant services and research lines |
| `data/european-equipment.geojson` | 89 sites | Equipment makers and suppliers of parts for semiconductor production |
| `data/eu-grants.json` | 54 operators | EU research-grant contributions per operator from CORDIS (Horizon 2020 and Horizon Europe) |
| `data/eu-grants-projects.json` | 8623 participations | The project-level CORDIS evidence behind `eu-grants.json` |
| `data/european-financials.json` | 56 companies with figures, 6 without | Company financials read from annual reports and filed accounts: revenue, results, R&D, capex, employees, revenue by segment and region, customer concentration and government grants. Every value carries the page and the quote it was read from |
| `data/european-financials.csv` | 56 + 6 | The headline figures of the financials layer as a flat table, one row per company |

Fab records by category: `volume_specialty` 34, `rd_pilot` 32, `substrate_epi` 22, `compound_semi` 21, `foundry` 14, `volume_logic` 5.
Fab records by status: `operational` 74, `expanding` 23, `rd_pilot` 14, `announced` 5, `under_construction` 6, `cancelled` 5, `closed` 1.
Countries with at least one fab record: 16.

## Fields

All three GeoJSON layers share a core: `id`, `company`, `site_city`, `country`,
`country_iso`, `in_eu`, `lat`, `lon`, `coord_precision`, `status`, `notes`,
`sources` (list of URLs), `confidence` (high / medium / low), `last_verified`
and a plain-language `summary`.

**Fab layer**

- `category`: one primary role. When several apply, the first in this order wins:
  `rd_pilot`, `substrate_epi`, `foundry`, `compound_semi`, `memory`,
  `volume_logic`, `volume_specialty`.
- Facets, each a closed list, derived from the record text:
  - `materials`: Si, SiC, GaN, GaAs, InP, Other
  - `functions`: Digital, Memory, Analog/mixed-signal, Power, RF, Sensing, Optoelectronics, Other
  - `form`: Integrated circuit, Discrete, MEMS, Passive, Wafer
  - `process`: the ten process families explained at
    [/atlas/chip-processes-explained/](https://richard-stahl.at/atlas/chip-processes-explained/)

  An empty facet means the record does not say.
- `owner`, `subsidy` and `capacity` are objects with their own `source`, `as_of`
  date and `verified` state.
- `wafer_size_mm`, `process_nodes`, `finest_node`, `finest_node_nm`,
  `year_opened` (first production, never a purchase or expansion year),
  `year_first_production`, `expected_production_year`, `employees` (site
  figure only), `investment_eur_million`, `site_id`.

**Units.** Capacity is always wafers per month. Investment and subsidy amounts
are always EUR millions. Where a source published another unit or currency, the
original figure is kept in `capacity.reported` or `investment_reported`, with
the exchange rate and its source.

**Missing values.** `gaps` records why a field is empty: `not_applicable`
(cannot apply), or `not_found` (a dated, documented search found no published
figure). Any other empty field has not been researched yet. No value is
estimated to fill a gap.

**Financials layer**

One entry per company, keyed by a short name. `in_atlas` says whether the
company is one of the atlas's profiled companies (it runs or builds a fab, a
back-end plant or makes equipment in Europe). 12 entries have `in_atlas: false`:
European semiconductor companies that design chips or supply the industry but
do not make chips in the sense of the atlas; `atlas_note` says why.
`atlas_ids` lists the `id` of each of the company's records in the fab,
back-end and equipment layers of this repository, so the layers join on it.

- `years.FYyyyy`: one fiscal year, named after the calendar year it ends in,
  with `period_end`, the accounting `standard`, the reporting `currency` and
  the `report` it was read from (title, `source` URL, `sha256` and retrieval
  date of the copy that was read).
- `figures`: `revenue`, `operating_income`, `net_income`, `rd_expense`, `capex`,
  `employees`. Each is an object with `value`, `unit` (`one`, `thousand`,
  `million`, `billion`, or `count` for employees), `page` and the verbatim
  `quote` from that page. `page` is empty for reports published as one web page.
- `segments` and `regions`: revenue split as the report prints it, with the
  report's own row names, the `basis` of the split and whether the rows add up
  to revenue (`complete`).
- `customers`: what the report discloses about customer concentration. `form`
  says which kind of disclosure it is (a count of customers above 10% of
  revenue, named customers, a statement that there is none, or a description
  only), and `statements` holds the sentences.
- `grants`: government grants as printed, each with a `kind` (`income`,
  `asset_deduction`, `cash_received`, `receivable`, `other`) and a
  `funding_type` (`grant`, `tax_credit` or `mixed`).
- `gaps`: why a field is empty, as in the other layers.
- `reporting_entity`: whose accounts the figures come from. `relation` is
  `same` for the company's own consolidated report, `legal_entity` for one
  legal entity's filed accounts, and `segment` or `parent_group` when the
  figures come from a parent's report. `unit_is_company: false` marks a unit
  that is wider than the company or only a part of it.
- `verification`: how the record was checked, with the date of the second
  read and the number of facts it covered.
- `coverage` replaces `years` for a company with no public figures: it lists
  every place searched and what was found there.

The CSV gives one row per company for its latest fiscal year, with money in
full units of the reporting currency. `comparable` is false for the
5 records whose figures cover a wider unit or only a part of the company.

## Read before you use it

- **Financial figures are as reported, not converted.** Currency, accounting
  standard and fiscal year differ between companies, and nothing is converted
  to euros or restated. Fiscal years end between March and December; compare
  with `period_end` in view.
- **Not every financial record is the company.** Where `comparable` is false
  (CSV) or `reporting_entity.unit_is_company` is false, the figures belong to a
  parent's segment or to one legal entity. Do not rank those against whole
  companies.
- **Tax credits are not grants.** US investment tax credits and European
  research allowances are often booked like grants. `funding_type` separates
  them; only `grant` entries are comparable with state aid.
- **Regions are each company's own definition.** One company splits revenue by
  shipment destination, another by the customer's head office. `regions.basis`
  says which; the shares are not comparable across companies.

- **Funding amounts are recorded approvals, not payments.** `subsidy` holds the
  approved aid ceiling or grant amount from the cited decision.
  `subsidy.amount_scope` says whether it applies to the site, the company or a
  shared programme. Only site-scoped grants should be summed per site.
  Historical clearance for the cancelled Rožnov project is retained in its
  notes, not in the structured site-aid amount.
- **EU research grants are per operator, never per site.** `eu-grants.json`
  sums CORDIS EU contributions across an operator's legal entities (2014–2026).
  Do not assign them to fabs or countries.
- **Coordinates vary in precision.** `coord_precision` is `site`, `city` or
  `region`. A coordinate audit is in progress, and some site positions will
  move in later releases.
- **Coverage is what could be sourced.** Absence from the data is not evidence
  that a site does not exist.

## How it was built

Records are compiled from primary sources wherever they exist: operator reports
and press releases, regulatory filings, and European Commission state-aid
decisions. Discovery and first drafts used AI-assisted research agents. A
separate verification pass then fetched each cited source and checked the
claim against it, and I reviewed the disputed cases by hand. Each record keeps
its sources, so you can check any value yourself. Records whose source could
not be confirmed say so in their `verified` state or notes. More on how I use
AI: [richard-stahl.at/ai-transparency/](https://richard-stahl.at/ai-transparency/).

The atlas is updated quarterly. Each release is described in a changelog post on
[richard-stahl.at/atlas/](https://richard-stahl.at/atlas/). This release:
[New Chip Fabs in Europe: Project Status and Funding, October 2026](https://richard-stahl.at/atlas/european-chip-fab-projects/).

The financials layer was built differently. An AI model read each company's
annual report or filed accounts and recorded every figure with its page and
quote. A program then checked that each value is printed in its quote and each
quote on its page, and that complete splits add up to revenue. A second AI
model, which did not see the first reading, re-read every fact in the report;
its objections were corrected and read again until none remained. I ruled on
the disputed cases. No person has re-read every figure, which is why each one
carries its quote: 1102 facts in this release can be checked against
the cited page.

## Cite

> Stahl, R. (2026). *European Semiconductor Atlas* (Version 2026.10.1) [Data set]. https://doi.org/10.5281/zenodo.23864138

See also [`CITATION.cff`](CITATION.cff).

## Licence and attribution

Data: [Creative Commons Attribution 4.0 International](LICENSE). Attribute as
"European Semiconductor Atlas, richard-stahl.at".

`eu-grants.json` and `eu-grants-projects.json` are derived from CORDIS open
data, © European Union, CC BY 4.0.

The `quote` fields of the financials layer are short excerpts from the
companies' own reports, reproduced as evidence for the figure beside them. They
remain the property of their publishers and are not covered by the CC BY
licence.

## Corrections

**6 December 2026**

- **Rožnov pod Radhoštěm, Czechia:** onsemi and the Czech ministry cancelled
  the planned integrated SiC device fab on 6 November; existing manufacturing
  continues. The Commission cleared a historical Czech aid ceiling of
  CZK 11,938,230,000 (about EUR 450 million), not EUR 11 billion and not a
  confirmed award or payment. [Joint statement](https://www.onsemi.com/company/newsroom/news-and-insights/onsemi-and-czech-ministry-of-industry-and-trade-agree-to-conclude-sic-expansion-project-reaffirm-partnership) · [Official Journal, SA.117291](https://eur-lex.europa.eu/eli/C/2026/1000/oj/eng) · [Commission announcement](https://ec.europa.eu/commission/presscorner/detail/en/ip_25_2757)
- **Espoo, Finland:** Micronova is an operating pilot facility with 200 mm
  capability. The separate Kvanttinova Hub is under construction, with building
  completion due in 2029. Its planned 200/300 mm piloting is not installed
  capacity. [VTT on Micronova](https://www.vttresearch.com/en/news-and-ideas/one-step-towards-european-excellence-microelectronics-vtt-completes-200-mm-silicon-0) · [VTT on Kvanttinova](https://www.vttresearch.com/en/news-and-ideas/new-chip-and-quantum-technology-hub-sharpen-finlands-global-edge-and-boost-growth) · [Espoo building permit](https://espoo.oncloudos.com/cgi/DREQUEST.PHP?id=20261687-15&page=meetingitem)

If you find an error, or you operate one of these sites and have better numbers,
open an issue or write to kontakt@richard-stahl.at. Corrections are applied
with attribution, and a figure confirmed by the operator replaces any secondary
source.
