# Data Dictionary — `conversational-pitch-norms` (v1.0.0)

Column-by-column schema and provenance for all five paired CSV/JSON tables under `data/`. Every JSON file wraps its table array under `records` with a shared metadata envelope (`dataset`, `version`, `published_utc`, `publisher`, `license`, `license_url`, `methodology_url`, `api_url`, `non_clinical_notice`, `table`, `row_count`).

---

## 1. `data/conversational-f0-norms.csv` / `.json` (6 rows)

Adult conversational fundamental frequency (`F0`, Hz) reference bands used by ShortConvos (`source_type = literature_reference_band`) alongside empirical spontaneous-speech corpus benchmarks from Yang (2024) (`source_type = corpus_distribution_benchmark`).

| Column | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `id` | string | slug | Unique row identifier (`shortconvos-adult-male`, `yang2024-spontaneous-all`, etc.). |
| `source_type` | string | enum | `literature_reference_band` or `corpus_distribution_benchmark`. |
| `speaker_group` | string | enum | `adult_male`, `adult_female`, or `all_adults`. |
| `label` | string | text | Human-readable label for the band or corpus group. |
| `speech_task` | string | enum | `conversational_speech` or `spontaneous_speech_corpus`. |
| `min_hz` | number / empty | Hz | Lower bound of reference band or non-outlier corpus span (empty when not reported separately in the cited summary). |
| `max_hz` | number / empty | Hz | Upper bound of reference band or non-outlier corpus span (empty when not reported separately). |
| `median_hz` | number | Hz | Typical median F0 (or inter-band midpoint `160` for the bimodal `all_adults` literature span). |
| `median_range_label` | string | text | Display label matching ShortConvos UI/API (`~115–120 Hz`, `~205–215 Hz`, `Bimodal by sex`, or exact corpus median). |
| `min_note` | string | 12-TET note | Closest equal-temperament musical note (`A4 = 440 Hz`) for `min_hz` (empty if `min_hz` is empty). |
| `max_note` | string | 12-TET note | Closest equal-temperament musical note for `max_hz`. |
| `median_note` | string | 12-TET note | Closest equal-temperament musical note for `median_hz`. |
| `span_semitones` | number / empty | semitones | `round(12 * log2(max_hz / min_hz), 2)` when both bounds are present. |
| `primary_source` | string | citation | Short citation naming primary literature source(s). |
| `primary_doi_or_isbn` | string | identifier | Verified DOI(s) and/or ISBN of the primary source(s). |
| `notes` | string | text | Scope, usage, and interpretation notes. |

---

## 2. `data/vocal-register-bands.csv` / `.json` (7 rows)

Contiguous pitch classification intervals covering the public API input domain (`50–500 Hz`), reproducing `describeVocalRegister(hz)` and `classifyBand()` in `shortconvos.com/api/v1/pitch-reference`.

| Column | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `band_order` | integer | `1..7` | Ascending pitch order from lowest to highest register. |
| `id` | string | slug | Machine-readable register slug (`very-low-bass` through `elevated-conversational`). |
| `min_hz_inclusive` | number | Hz | Lower Hz boundary of the interval (inclusive, except where the preceding band's `max_inclusive` is `true`, in which case this band starts strictly above `min_hz_inclusive`). |
| `max_hz_exclusive` | number | Hz | Upper Hz boundary of the interval. |
| `max_inclusive` | boolean | `True`/`False` | Whether the upper boundary itself belongs to this interval (matching `<= 155` and `<= 255` in `describeVocalRegister`). |
| `min_note` | string | 12-TET note | Closest musical note for `min_hz_inclusive`. |
| `max_note_boundary` | string | 12-TET note | Closest musical note for `max_hz_exclusive`. |
| `register_descriptor` | string | text | Exact human-readable descriptor returned by `GET /api/v1/pitch-reference?hz=<value>`. |
| `vs_all_adults` | string | enum | Band position relative to All-Adult span (`85–255 Hz`): `below`, `within`, or `above`. |
| `vs_adult_male` | string | enum | Band position relative to Adult Male band (`85–155 Hz`): `below`, `within`, or `above`. |
| `vs_adult_female` | string | enum | Band position relative to Adult Female band (`165–255 Hz`): `below`, `within`, or `above`. |

---

## 3. `data/speaking-rate-norms.csv` / `.json` (12 rows)

Conversational English active speaking-rate benchmark (`row_type = reference_band`, 1 row) plus deterministic `WPM` ↔ `syllables/sec` conversion rows from `100` to `200 WPM` (`row_type = conversion_point`, 11 rows) using ShortConvos' `1.45 syllables/word` conversion factor.

| Column | Type | Unit / Format | Description |
| --- | --- | --- | --- |
| `id` | string | slug | Unique row identifier. |
| `row_type` | string | enum | `reference_band` or `conversion_point`. |
| `label` | string | text | Human-readable band or conversion label. |
| `wpm_min` | integer | WPM | Lower words-per-minute value (equals `wpm_max` for conversion points). |
| `wpm_max` | integer | WPM | Upper words-per-minute value. |
| `syllables_per_sec_min` | number | syllables/sec | Equivalent syllables per second at `1.45 syllables/word` (`wpm * 1.45 / 60`). |
| `syllables_per_sec_max` | number | syllables/sec | Upper equivalent syllables per second. |
| `syllables_per_word_factor` | number | syllables/word | Fixed conversion factor (`1.45`). |
| `pause_handling` | string | enum | `active_speech_excluding_pauses_over_0.5s`. |
| `primary_source` | string | citation | Primary paper or implementation source. |
| `primary_doi` | string | DOI | Verified DOI(s). |
| `notes` | string | text | Methodological context and conversion formula. |

---

## 4. `data/acoustic-metric-definitions.csv` / `.json` (22 rows)

Exact constants, decision thresholds, mathematical formulas, and scoring weights used in ShortConvos' browser Web Audio DSP pipeline (`audio-dsp.ts`, `public-api.ts`, and `/methodology`).

| Column | Type | Description |
| --- | --- | --- |
| `id` | string | Unique parameter slug. |
| `category` | string | Subsystem (`pitch_estimation`, `pitch_conversion`, `summary_statistics`, `pressure_drift`, `capture_framing`, `speaking_cadence`, `public_api`, `scoring_rubric`). |
| `symbol_or_name` | string | Exact constant or function name in ShortConvos' implementation. |
| `value` | string | Exact numeric value, range, weight vector, or formula. |
| `unit` | string | Measurement unit (`Hz`, `semitones`, `seconds`, `samples`, `ratio`, `percent`, etc.). |
| `definition` | string | Plain-language technical definition of how the constant or rule operates. |
| `code_reference` | string | Source module or documentation page where the constant is defined. |

---

## 5. `data/literature-citations.csv` / `.json` (8 rows)

Machine-readable bibliography of all eight peer-reviewed speech-acoustics and speech-perception sources cited on `https://shortconvos.com/methodology`.

| Column | Type | Description |
| --- | --- | --- |
| `id` | string | Citation key (`baken-orlikoff-2000`, `simpson-2009`, etc.). |
| `authors` | string | Author list. |
| `year` | integer | Publication year. |
| `title` | string | Full publication title. |
| `venue` | string | Journal, conference proceedings, or book publisher. |
| `doi_or_isbn` | string | Verified DOI or ISBN-13. |
| `url` | string | Canonical resolver URL (`https://doi.org/...` or OpenLibrary ISBN link). |
| `role_in_pipeline` | string | Specific metric, band, or policy grounded by this citation. |
