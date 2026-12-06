# Quran Word-Level Timings

Word-by-word timing data for Quran recitations, one JSON file per surah, per reciter.

> ## ⚠️ Work in progress
> This project is **not finished yet**. File formats, folder layout, and the list of
> reciters may change without notice. Timings have **not been fully verified**, so do
> not treat them as production-ready. See [Status](#status) and
> [Known limitations](#known-limitations).

---

## What is this?

Many Quran tools need to know *when* each word is recited, for example to highlight words
in sync with audio, build caption tracks, or create recitation videos. Verse-level timing
is easy to find. Word-level timing is much harder to find openly.

This repository collects word-level timing files for complete recitations (all 114 surahs)
by multiple reciters, so developers and creators can build accessible Quran tools without
having to generate timings from scratch.

The data was created for [Ayah Studio / Tarteel Video — *replace with your project name and link*].

## Contents

```
reciters/
├── <reciter-id>/
│   ├── 001.json    # Al-Fatihah
│   ├── 002.json    # Al-Baqarah
│   ├── ...
│   └── 114.json    # An-Nas
└── ...
```

- Only reciters with **all 114 surah files present** are included.
- Reciter folders use lowercase, hyphenated IDs (for example `badr-turki`).
- File names are the zero-padded surah number (`001`–`114`).

## Data format

> **TODO:** Replace this section with the real schema. The example below is a
> placeholder showing the kind of information a file typically holds. Check it against
> your actual JSON before publishing.

```jsonc
{
  "surah": 1,
  "reciter": "reciter-id",
  "verses": [
    {
      "ayah": 1,
      "words": [
        { "index": 0, "text": "…", "start": 0.00, "end": 0.00 }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `start`, `end` | Word start and end time, in **seconds** (TODO: confirm unit) |
| `ayah` | Verse number within the surah |
| `index` | Word position within the verse, starting at 0 (TODO: confirm) |

## Reciters

> **TODO:** Fill in after the final list is prepared.

| Reciter ID | Name | Style | Surahs | Verified |
|---|---|---|---|---|
| `…` | … | Murattal / Mujawwad | 114/114 | ❌ |

## Status

| Item | State |
|---|---|
| Collecting complete reciter sets | In progress |
| Format documentation | In progress |
| Automated validation (all 114 files, valid JSON, no negative durations) | Planned |
| Manual accuracy review | Planned |
| Public release (v1.0) | Not started |

## Known limitations

- **Accuracy is not guaranteed.** Boundaries may be early or late, especially in long
  elongations (madd), pauses (waqf), and fast recitations.
- **Not every reciter is included.** Reciters with missing surahs are intentionally left out.
- **The schema may change** before v1.0.
- **Text must come from your own Quran source.** These files describe timing; always display
  Quran text from a trusted, verified mushaf source.

## How the timings were made

> **TODO:** Describe your method honestly (for example: forced alignment against the
> recitation audio, calibration against reference data, manual checks). Do not claim
> manual verification that has not been done.

## Usage

```js
// Example: find the word being recited at time t (seconds)
const data = await (await fetch("reciters/reciter-id/001.json")).json();

function wordAt(t) {
  for (const verse of data.verses) {
    for (const w of verse.words) {
      if (t >= w.start && t < w.end) return { ayah: verse.ayah, word: w };
    }
  }
  return null;
}
```

Tip: start highlighting about 30–50 ms before `start`. Early highlights usually feel more
accurate than late ones.

## Licensing and attribution

> **TODO — important:** decide and fill in before making this repository public.

- **Timing data license:** _(for example CC BY 4.0 or CC0, your choice)_
- **Code license:** _(for example MIT)_
- **Audio:** This repository contains **timing data only, not audio**. The recitations
  themselves belong to their respective reciters and publishers. Make sure you have the
  right to publish timings derived from each recording, and list sources here.
- **Quran text:** Not included.

## Roadmap

- [ ] Finalize and document the JSON schema
- [ ] Add a validation script and run it in CI
- [ ] Measure timing accuracy against reference data and publish the results
- [ ] Add per-file metadata (source, method, date, version)
- [ ] Release v1.0

## Contributing

Issues and pull requests are welcome, especially:

- timing errors (include reciter, surah, ayah, word index, and what you observed)
- schema or documentation improvements
- validation tools

Please do not submit audio files or Quran text copied from sources you do not have rights to.

## Disclaimer

This is an independent, unofficial project provided **as is**, without warranty. It is a
technical aid and is not a substitute for a qualified Quran teacher or a verified mushaf.

## Contact

_Your name / GitHub handle / link to your project._
