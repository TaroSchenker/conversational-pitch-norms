# Conversational Pitch Norms (F0) & Speech Cadence Reference Dataset (JSON and CSV)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![Hugging Face dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-shortconvos%2Fconversational--pitch--norms-yellow)](https://huggingface.co/datasets/shortconvos/conversational-pitch-norms) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25387482.svg)](https://doi.org/10.5281/zenodo.25387482)

Machine-readable reference tables for adult conversational fundamental frequency (`F0`, Hz), vocal-register intervals (`A4 = 440 Hz`, 12-TET), speaking-rate benchmarks (`WPM` and `syllables/sec`), reproducible browser Web Audio acoustic-pipeline constants, and peer-reviewed speech-acoustics citations from [ShortConvos](https://shortconvos.com).

- **Conversational F0 norms & corpus benchmarks** — Adult Male (`85–155 Hz`, median `~115–120 Hz`), Adult Female (`165–255 Hz`, median `~205–215 Hz`), All-Adult span (`85–255 Hz`), plus Yang (2024) American English spontaneous-speech corpus medians (`113 Hz` male, `181 Hz` female, `145 Hz` pooled; non-outlier span `75–339 Hz`)
- **7 contiguous vocal-register descriptor bands** — exact Hz intervals, 12-TET note boundaries, and cross-group comparisons used by ShortConvos' public REST API
- **Speaking-rate & syllable-cadence reference** — typical conversational English active pace (`120–160 WPM` / `2.9–3.9 syllables/sec` at `1.45 syllables/word`, excluding pauses `> 0.5 s`) and deterministic WPM↔syllables/sec conversion table (`100–200 WPM`)
- **22 reproducible Web Audio DSP definitions** — normalized autocorrelation bounds (`65–340 Hz`), sub-harmonic `2T/3T` octave guards, `±7 st` running-median jump guard, `±1.5 st` calm-vs-pressure drift band (`12 * log2(roundHz / calmHz)`), RMS syllable-peak smoother, and delivery scoring weights
- **8 peer-reviewed speech-science citations** — every source verified with DOI or ISBN

Contains literature-grounded reference standards and signal-processing specifications only — no user audio, no personally identifiable data, no first-party user counts, and no clinical cutoffs. Licensed under **CC BY 4.0**.

Primary documentation, interactive browser tools, and read-only JSON API:
- [Acoustic & Scoring Methodology](https://shortconvos.com/methodology)
- [Public API v1 & Integrations](https://shortconvos.com/developers) (`GET https://shortconvos.com/api/v1/pitch-reference?hz=140`, CORS `*`, no API key)
- [Voice Pitch Analyzer](https://shortconvos.com/voice-pitch-analyzer) · [Deep Voice Test](https://shortconvos.com/deep-voice-test) · [Speaking Speed Test](https://shortconvos.com/speaking-speed-test) · [Voice Analyzer](https://shortconvos.com/voice-analyzer)

---

## Files

| File | Format | Rows | What it is |
| --- | --- | ---: | --- |
| `data/conversational-f0-norms.csv` / `.json` | CSV, JSON | 6 | Literature F0 reference bands (Baken & Orlikoff 2000; Simpson 2009) and spontaneous-speech corpus benchmarks (Yang 2024) with 12-TET musical notes and semitone spans |
| `data/vocal-register-bands.csv` / `.json` | CSV, JSON | 7 | Contiguous `50–500 Hz` vocal-register classification intervals matching `GET /api/v1/pitch-reference` |
| `data/speaking-rate-norms.csv` / `.json` | CSV, JSON | 12 | Conversational English cadence benchmark (`120–160 WPM`) plus 11 conversion points (`100–200 WPM`) at `1.45 syllables/word` |
| `data/acoustic-metric-definitions.csv` / `.json` | CSV, JSON | 22 | Exact constants, thresholds, formulas, and weights from ShortConvos' browser DSP pipeline |
| `data/literature-citations.csv` / `.json` | CSV, JSON | 8 | Structured bibliography of the 8 peer-reviewed papers and reference texts with DOIs/ISBN and pipeline roles |

Full field schemas and mathematical formulas are documented in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

---

## Snapshot Highlights

### 1. Adult Conversational Pitch (F0) Norms & Corpus Benchmarks

| Label | Source Type | Min Hz | Max Hz | Median Hz | Median Note (A4=440) | Span (st) | Source |
| --- | --- | ---: | ---: | ---: | --- | ---: | --- |
| Adult Male Conversational | Literature band | 85 | 155 | 118 (`~115–120`) | A#2 | 10.40 | Baken & Orlikoff (2000); Simpson (2009) |
| Adult Female Conversational | Literature band | 165 | 255 | 210 (`~205–215`) | G#3 | 7.54 | Baken & Orlikoff (2000); Simpson (2009) |
| All-Adult Conversational Span | Literature band | 85 | 255 | 160 *(bimodal)* | D#3 | 19.02 | Baken & Orlikoff (2000); Simpson (2009) |
| American Spontaneous — Male | Corpus benchmark | — | — | 113 | A2 | — | Yang (2024), DOI `10.13064/KSSS.2024.16.1.011` |
| American Spontaneous — Female | Corpus benchmark | — | — | 181 | F#3 | — | Yang (2024), DOI `10.13064/KSSS.2024.16.1.011` |
| American Spontaneous — Combined | Corpus benchmark | 75 | 339 | 145 | D3 | 26.12 | Yang (2024), DOI `10.13064/KSSS.2024.16.1.011` |

### 2. Core Formulas

- **Musical note (12-TET, `A4 = 440 Hz`):** `MIDI = round(69 + 12 * log2(Hz / 440))`
- **Calm-vs-pressure pitch drift:** `drift_st = 12 * log2(roundMedianHz / calmMedianHz)` (within `±1.5 st` = held steady; `> +1.5 st` = pitch rose; `< -1.5 st` = pitch dropped; requires `>= 40` voiced frames in both calm and pressure recordings)
- **Expressive pitch spread:** `pitchRangeSt = 12 * log2(p85Hz / p15Hz)` (trimmed 15th–85th percentile range)
- **Active speaking cadence:** `estimatedWpm = round((syllablesPerSec * 60) / 1.45)` over active speech frames (leading/trailing silence and pauses `> 0.5 s` excluded; RMS syllable-peak gap `>= 110 ms`)

---

## Live Public REST API (No Key, CORS `*`)

ShortConvos serves live Hz-to-note and conversational band lookups at:

```sh
curl "https://shortconvos.com/api/v1/pitch-reference?hz=140"
```

---

## Quickstart

### Hugging Face `datasets`

The same tables are on the Hugging Face Hub as [`shortconvos/conversational-pitch-norms`](https://huggingface.co/datasets/shortconvos/conversational-pitch-norms) (configs `default`, `vocal_register_bands`, `speaking_rate_norms`, `acoustic_metric_definitions`, `literature_citations`):

```python
from datasets import load_dataset

f0 = load_dataset("shortconvos/conversational-pitch-norms", split="train")
dsp = load_dataset("shortconvos/conversational-pitch-norms", "acoustic_metric_definitions", split="train")
```

### Python

```python
import csv
import math

with open("data/conversational-f0-norms.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(f"{row['id']:28s} median={row['median_hz']} Hz ({row['median_note']})")

def pitch_drift_semitones(calm_hz: float, pressure_hz: float) -> float:
    return round(12.0 * math.log2(pressure_hz / calm_hz), 1)

print("118 Hz -> 130 Hz drift:", pitch_drift_semitones(118, 130), "st")
```

### JavaScript / Node.js

```js
import { readFileSync } from "node:fs";

const norms = JSON.parse(readFileSync("data/conversational-f0-norms.json", "utf8"));
const metrics = JSON.parse(readFileSync("data/acoustic-metric-definitions.json", "utf8"));

for (const row of norms.records) {
  console.log(row.id, row.median_hz, "Hz", row.median_note);
}
console.log("Loaded DSP definitions:", metrics.row_count);
```

---

## Non-Clinical Scope & Limitations

- **Descriptive reference bands, not clinical norms:** Pitch bands and the `±1.5 st` calm-vs-pressure drift band are practical communication-practice references, not medical diagnostics or speech-pathology cutoffs.
- **No first-party user counts:** This v1.0.0 release packages verified literature bands and exact DSP formulas only; no user audio or individual speaker records are stored or distributed.
- **Pause-handling sensitivity:** Conversational WPM shifts materially depending on whether inter-phrase pauses are included or excluded (Yuan, Liberman & Cieri 2006). Always note that ShortConvos' cadence estimate measures active speaking pace excluding pauses longer than `0.5 s`.
- **Microphone and room effects:** Laptop echo cancellation, distant microphones, and ambient noise can widen measured pitch variance.

---

## Citation

```bibtex
@dataset{shortconvos_2026_conversational_pitch_norms,
  author       = {{ShortConvos}},
  title        = {{Conversational Pitch Norms (F0), Semitone Drift and Speech Cadence Reference Dataset}},
  year         = 2026,
  publisher    = {Known by One, LLC},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25387482},
  url          = {https://shortconvos.com/methodology},
  note         = {Literature-grounded adult F0 norms, vocal-register intervals, speaking-rate benchmarks, and browser Web Audio DSP definitions. CC BY 4.0.}
}
```

Plain-text attribution:
> Conversational pitch norms and speech cadence reference dataset by [ShortConvos](https://shortconvos.com/methodology) (CC BY 4.0).

---

## License

Data files (`data/*.json`, `data/*.csv`) and documentation are Copyright 2026 Known by One, LLC, publisher of [ShortConvos](https://shortconvos.com), licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE](LICENSE).
