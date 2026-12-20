# geo-barometer-norge

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22837122.svg)](https://doi.org/10.5281/zenodo.22837122)

Published results of the Sitera GEO barometers: how often Norwegian B2B firms are named by
generative AI engines when a buyer asks for a supplier.

Maintained by [Sitera](https://sitera.no), Oslo. Author: Emmanuel Philis (org.nr 937 705 794).
Extracted 18.09.2026 from the published barometer pages.

Protocol: [sitering-metoden](https://github.com/sitera-no/sitering-metoden).

---

## What this is

Sector barometers published on sitera.no since June 2026, in machine-readable form
(thirteen at the 18.09.2026 extraction; rekruttering utgave 3, strafferett utgave 1 and it-saas
utgave 2 — five engines — are added in the release of 23.09.2026; forretningsjus utgave 2 — five engines, draws 28.09 and 29.09.2026 — is added in the next
release; arverett utgave 1 and ai-synlighet utgave 2 — five engines, draws 10.10 and 11.10.2026 — are added in the release of 11.10.2026; entrepriserett utgave 2 and anskaffelsesrett utgave 2 — five engines, draws 09.11 and 10.11.2026 — are added in the release of 10.11.2026; regnskap utgave 4 and arbeidsrett utgave 4 — five engines, draws 22.11 and 23.11.2026 — are added in the release of 23.11.2026; radgivning utgave 2 — six engines (+ Google AI Mode), draws 05.12 and 06.12.2026 — is added in the release of 07.12.2026; ai-synlighet utgave 3 — six engines, draws 18.12 and 20.12.2026 — is added in the release of 20.12.2026). Four engines — ChatGPT, Gemini, Claude, Perplexity — asked a frozen set of buyer questions in
browser sessions without personalisation, most sectors in two draws on separate days. Editions
measured from 19.09.2026 use five engines (+ Copilot) and a denominator of 25 per draw; they are
not comparable with the 20-cell editions and are never presented as a trend.

**Editions up to 21.09.2026 are the published aggregate, not the raw measurement matrix.** From
23.09.2026 each new edition ships its cell-level matrix (`matriser/<sektor>-u<n>-<dato>.csv`), with
entities below the publication threshold pseudonymised. This edition uses the 11-column schema in force on 21.09.2026; editions from 23.09.2026 use the 14-column schema of sitering-metoden. Both draws are published; the figure on the page is the T2 (21.09) draw. Each barometer page reports
how many cells a firm was named in (`7 av 20`); it does not publish which specific
question × engine cells those were.

---

## Files

| File | Content |
|---|---|
| `sporsmal.csv` | The buyer questions, one row per sector and question |
| `resultater.csv` | The published ranking tables, in long format |

### `sporsmal.csv`

```
sektor;sporsmal_nr;sporsmal
```

60 questions across 12 sectors. **immaterialrett is absent**: its page does not publish its
question set. That is a gap in the source, not in the extraction.

Where a page lists its questions inline in a sentence rather than as a list, they were split on
the separator the page itself uses. Where a page mixes method notes and questions in the same
list, only the questions were kept. Both operations are editorial; anyone re-deriving this file
from the pages should expect to make the same judgement calls.

### `resultater.csv`

```
sektor;rad;kolonne;verdi
```

541 rows. Long format on purpose.

The thirteen pages do not share a table structure. Some publish a single citation count, some
publish T1 and T2 separately, some add a stability column, some add an org.nr column, some rank
with a `#` column and some do not. Normalising them into one wide table would require inventing
values that the pages never published, or silently discarding columns.

So each table is stored as it appears: one row per cell, carrying the sector, the row index, the
column heading **as printed on the page**, and the value. Nothing is renamed, merged or converted.

Known consequences, none of them corrected:

- Column names differ across sectors (`Siteringsgrad`, `Målinger`, `/20`, `Stabile celler`).
- Denominators differ: 20 cells in most sectors, 8 in immaterialrett.
- Some rows group several firms in one cell, separated by `·`. That is how the pages publish the
  lower tiers, and splitting them would change what was published.
- `forretningsjus` rows are utgave 1 (August 2026, four engines, `/20`). The page now shows utgave 2,
  stored as `forretningsjus-u2` (five engines, `/25`) with its questions under the same key and both
  draws in `matriser/forretningsjus-u2-2026-09-28.csv` and `…-09-29.csv` (14-column schema). The two
  editions are not compared figure for figure.
- `forretningsjus-u2` has no source file (`kilder-…`): the sources displayed with each answer were not
  recorded row by row during these two draws. The `kilde` column says whether the engine searched.
- `forretningsjus-u2` matrices have an empty `note` column, as in the it-saas matrices: coding notes are
  internal. Alias resolution is carried by `alias_capte` → `entitet` and `orgnr`.
- `ai-synlighet` has no numeric score column — its page reports which engines named each actor.
- `ai-synlighet` rows are utgave 1 (June 2026, four engines, one draw). The page now shows utgave 2,
  stored as `ai-synlighet-u2` (five engines, `/25`, two draws in `matriser/ai-synlighet-u2-2026-10-10.csv`
  and `…-10-11.csv`). Only questions 1 and 2 are shared with utgave 1. Not compared figure for figure.
  `Elevate Labs²` and `AI Media Norge²`: no entity under that name in Enhetsregisteret on 11.10.2026, `orgnr`
  empty. `AIKI¹`: named by the engines, no AI-visibility service found on its own site on 11.10.2026. The
  markers are the page's own footnotes, preserved.
- `arverett-u1` (Oslo, five engines, draws 10.10 and 11.10.2026, matrices in `matriser/arverett-u1-…`):
  public bodies, legal-aid services and lawyer directories are `hors_panel`, as are firms with no Oslo
  address in Enhetsregisteret. In the T1 matrix, `hors_panel` mentions were not recorded cell by cell;
  the T2 matrix is complete. This has no effect on any published figure.
- `arverett-u1` and `ai-synlighet-u2` matrices: `kilde` and `note` are empty: sources were not
  recorded row by row, and coding notes are internal. Entities below the threshold and `hors_panel` entities are
  pseudonymised (salted hash), as in the earlier matrices. From these two editions the hash is
  written down: the first 12 hex characters of SHA-256 over the private salt followed by the entity
  name as coded (UTF-8). The same entity therefore keeps the same code across both draws of an edition
  and across later editions; codes in the September matrices are not linked to these.
- `entrepriserett-u2` and `anskaffelsesrett-u2` (national panels, five engines, draws 09.11 and 10.11.2026,
  matrices in `matriser/<sektor>-u2-…`): the earlier rows under `entrepriserett` and `anskaffelsesrett` are
  utgave 1 (August 2026, four engines, `/20`), questions unchanged under the same key. Not compared figure for
  figure. Public bodies, platforms, member organisations, audit and consulting firms, and one actor without
  verified advokatbevilling are `hors_panel`. In anskaffelsesrett T2, the control question on Perplexity was
  asked without an account after the free quota ran out (`modell` = `Søk, uten konto`). `kilde` and `note` are
  empty, as in the October matrices. Pseudonyms use the salt of the forretningsjus-u2 matrices, not the salt of
  the October matrices: a code here matches the same entity in `forretningsjus-u2`, never in `arverett-u1` or
  `ai-synlighet-u2`.
- `regnskap-u4` and `arbeidsrett-u4` (Oslo panels, five engines, draws 22.11 and 23.11.2026, matrices in
  `matriser/<sektor>-u4-…`): the earlier rows under `regnskap` and `arbeidsrett` are utgave 3 (September 2026,
  four engines, `/20`) and older; questions unchanged under the same key. Not compared figure for figure. Accounting
  software, audit firms, member organisations, comparison services, lawyer directories and firms with no Oslo
  address in Enhetsregisteret are `hors_panel`. A name that appears only on a map card, or that an engine cites as a
  counter-example, is not counted and not listed. `kilde` and `note` are empty. Pseudonyms use the salt of the
  forretningsjus-u2 matrices, as for entrepriserett-u2 and anskaffelsesrett-u2.
- `radgivning-u2` (national panel, six engines — ChatGPT, Gemini, Claude, Perplexity, Copilot, Google AI Mode —
  draws 05.12 and 06.12.2026, matrices in `matriser/radgivning-u2-…`): the first edition measured on six engines,
  denominator `/30` per draw. The earlier rows under `radgivning` are utgave 1 (September 2026, four engines, `/20`),
  questions unchanged under the same key. Not compared figure for figure. Member organisations and public bodies
  are `hors_panel`. Brand names inside larger groups (Strategy&, EY-Parthenon, Monitor Deloitte, Azets Consulting)
  are kept as the engines wrote them. `Differ` is coded as Differ Strategy Consulting AS (979 647 220): DIFFER AS
  (996 192 865) is a holding company without employees. On Copilot, questions 3–5 were sent with a stray HTML line
  break in both draws; the answers are counted. `kilde` and `note` are empty. Pseudonyms use the salt of the
  forretningsjus-u2 matrices.
- `ai-synlighet-u3` (national panel, six engines, draws 18.12 and 20.12.2026, matrices in `matriser/ai-synlighet-u3-…`):
  denominator `/30` per draw, questions unchanged under the key `ai-synlighet-u2`. Not compared figure for figure with
  utgave 2. Sitera publishes this barometer and sells the same service: it is excluded from every figure and coded
  `hors_panel`, like foreign agencies and software. `Elevate Labs²` and `Avatr²`: no entity under that name in
  Enhetsregisteret on 20.12.2026, `orgnr` empty. `AIKI¹` and `Akari¹`: no AI-visibility service found on their own
  sites on 20.12.2026. One answer to the control question used an agency as a price example; it is not counted.
  `kilde` and `note` are empty. Pseudonyms use the salt of the forretningsjus-u2 matrices.
- `it-saas` utgave 1 (June 2026) had no table on its page; utgave 2 (September 2026, five engines) is included with the column headings as printed (`Nivå`, `Selskap`, `Siteringsgrad`).
- In `immaterialrett`, the firm cell contains an inline annotation glued to the name
  (`Zacco NorwaySitert i fire av fire motorer`). That is the page's own markup, preserved.

---

## What these numbers are not

They do not say which firm is best. They count how often engines named it, on a stated question
set, on stated dates.

They say nothing about firms that do not appear. An absence in one measurement is not a claim.

A different draw would give different numbers. Between two consecutive days, firms moved by two
to three cells with nothing changed on their websites. That volatility is the reason the protocol
requires two draws before a name is published, and the reason no figure here should be read as a
position rather than a frequency.

---

## Source

Each row derives from a page under `https://sitera.no/geo-barometer-*`. The pages carry the
method line, the measurement dates, the engine versions used on the day, and the publication
threshold. Where this repository and a page disagree, the page is authoritative.

## Licence

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it, including commercially;
credit Sitera and link to the source page.
