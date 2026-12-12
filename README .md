# Persian Medical NER Dataset (DISEASE / DRUG)

A hand-annotated named-entity-recognition (NER) dataset for **Persian medical text**, with two entity types: `DISEASE` and `DRUG`.
Built with a written annotation guideline, two independent annotators, inter-annotator agreement measurement and adjudication.

> Authors: Nasrin Abdipour, Mohammad Jokar (December 2026).

## Overview

| | |
|---|---|
| Language | Persian (Farsi) |
| Domain | Medical, encyclopedic text |
| Labels | `DISEASE`, `DRUG` |
| Sentences | 1,000 |
| Entities | 852 (611 DISEASE, 241 DRUG) |
| Sentences with at least one entity | 552 |
| Annotation tool | Label Studio |
| Agreement (200 shared sentences) | Token-level Cohen's kappa = 0.82; entity-level F1 = 0.82 |
| License | CC BY-SA 4.0 |

Persian medical NER resources with manual labels and a written guideline are scarce; this dataset is a small, carefully documented step toward filling that gap.

## Repository contents

| File | Description |
|---|---|
| `labeled_dataset.jsonl` | Main file. One sentence per line with character-offset entities |
| `labeled_dataset.conll` | Token-level BIO format (tab separated), blank line between sentences |
| `labeled_dataset.csv` | Spreadsheet-friendly version (UTF-8) |
| `guideline_v1.pdf` | Annotation guideline v1.1, used in round 1 |
| `guideline_v2.pdf` | Annotation guideline v2.0, revised after adjudication, used in round 2 |
| `Report_NER.pdf` | One-page description of the dataset and its metrics |
| `LICENSE` | License notice (CC BY-SA 4.0) |

## Data format

### JSONL (`labeled_dataset.jsonl`)

```json
{
  "id": 3,
  "origin": "shared",
  "source_page": "page title on Persian Wikipedia",
  "text": "sentence text",
  "entities": [
    {"start": 0, "end": 7, "label": "DISEASE", "text": "surface form"}
  ]
}
```

- `id`: sentence number (1 to 1000).
- `origin`: `shared` (200 sentences labeled by both annotators, then adjudicated), `mine` (400 sentences labeled by Nasrin Abdipour) or `partner` (400 sentences labeled by Mohammad Jokar).
- `source_page`: the Persian Wikipedia article the sentence came from.
- `entities`: list of spans. `start` and `end` are character offsets into `text` (`text[start:end]` is the entity string). Sentences without entities have an empty list.

### CoNLL (`labeled_dataset.conll`)

One token per line as `token<TAB>tag`, tags in BIO format: `O`, `B-DISEASE`, `I-DISEASE`, `B-DRUG`, `I-DRUG`. Sentences are separated by a blank line (1,000 sentences).

### CSV (`labeled_dataset.csv`)

Columns: `id`, `source_page`, `text`, `entities`. The `entities` column lists spans as `LABEL:text`, separated by ` | `.

## Quick start

```python
import json

with open("labeled_dataset.jsonl", encoding="utf-8") as f:
    data = [json.loads(line) for line in f]

print(len(data))                 # 1000
ex = next(d for d in data if d["entities"])
for e in ex["entities"]:
    assert ex["text"][e["start"]:e["end"]] == e["text"]
    print(e["label"], e["text"])
```

## Statistics

| Sentences | Entities | DISEASE | DRUG | Sentences with entities |
|---|---|---|---|---|
| 1000 | 852 | 611 | 241 | 552 |

| `origin` | Annotator(s) | Sentences | Entities |
|---|---|---|---|
| `shared` | Nasrin Abdipour and Mohammad Jokar (adjudicated) | 200 | 178 |
| `1` | Nasrin Abdipour | 400 | 366 |
| `2` | Mohammad Jokar | 400 | 308 |

## How the dataset was built

**Source.** Persian Wikipedia medical pages (15 diseases and 15 drugs), fetched with the Wikipedia API. The text was split into sentences of 8 to 40 words, duplicates were removed, and 1,000 sentences were sampled at random. Text type: encyclopedic (not scientific articles, not clinical notes).

**Guideline.** A written guideline defines each label, gives examples, lists what is *not* labeled (symptoms, body organs, viruses, drug classes, natural hormones, etc.) and fixes the decision for borderline cases. Version 1 was used in round 1; version 2 was written after reviewing the disagreements.

**Round 1 (agreement study).** 200 sentences were labeled independently by both annotators, without pre-labels.

- **Token-level** Cohen's kappa = **0.82**; raw agreement 97.7% over 4,056 tokens
- **Entity-level** exact-match F1 between the two annotators = **0.82**

These are two different metrics computed at different levels (tokens vs. whole entity spans); they happen to have the same value here.

**Adjudication.** 61 disagreements were categorized in a table and resolved using guideline rules (for example: viruses are not labeled; the word "disease" stays inside an entity when it is part of the official name; natural hormones are not labeled). This produced guideline v2.

**Round 2.** Because agreement was good, the remaining 800 sentences were split in half (400 per annotator). To speed up work, a lexicon-based pre-labeling (dictionary of disease and drug names) was applied, and every sentence was then reviewed and corrected by hand.

The 200 shared sentences with two annotators and adjudication are the highest-quality part of the dataset.

## Labels

| Label | Meaning | Examples |
|---|---|---|
| `DISEASE` | Name of a specific disease, disorder, syndrome, infection or cancer | diabetes, asthma, migraine, Alzheimer's, pneumonia |
| `DRUG` | Name of a specific drug or pharmaceutical substance (generic or brand) | paracetamol, metformin, aspirin, penicillin, insulin |

See `guideline_v2.pdf` for the complete rules and borderline cases.

## Limitations

- Small size (1,000 sentences, 852 entities) and only two entity types.
- Encyclopedic Wikipedia style; models may not transfer directly to clinical notes or scientific papers.
- Only 200 sentences were annotated by two people. The other 800 were annotated by one person each, with lexicon pre-labels that may have biased annotators toward dictionary entries.
- Annotation follows guideline rules (for instance viruses and drug classes are not labeled), which may differ from other medical NER schemes.
- The data is **not split** into train/dev/test yet, so it is a labeled corpus, not yet a ready-to-use benchmark; no model results are reported.

## Next steps



## License

The dataset annotations and documentation are released under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

The source text was collected from Persian Wikipedia, whose text is itself available under CC BY-SA. The Wikipedia article for each sentence is recorded in the `source_page` field; please refer to the original pages for attribution and licensing information.

When using this dataset, please:
- Credit the dataset authors: Nasrin Abdipour and Mohammad Jokar.
- Attribute Persian Wikipedia as the source of the original text.
- Include a link to this repository.
- Distribute adaptations under the same license, where applicable.

## Citation

```bibtex
@misc{abdipour_jokar_2026_persian_medical_ner,
  title        = {Persian Medical NER Dataset (DISEASE / DRUG)},
  author       = {Abdipour, Nasrin and Jokar, Mohammad},
  year         = {2026},
  howpublished = {GitHub repository, course project, Advanced NLP},
  note         = {Text from Persian Wikipedia, CC BY-SA 4.0}
}
```

## Contributors

This dataset was collaboratively developed by:

- **Nasrin Abdipour**: dataset annotation and development.
- **Mohammad Jokar**: dataset annotation and development.

Both contributors took part in the annotation process. They independently annotated separate subsets of 400 sentences each, and annotated and adjudicated the 200 shared sentences together.

Course project for *Advanced Natural Language Processing*, instructor: Dr. Shahla Nemati.

## Contact
## Contact

For questions or feedback, please open an issue in this repository, or contact the authors on GitHub:

- Nasrin Abdipour: [@nasrinap](https://github.com/nasrinap)
- Mohammad Jokar: [@moh-jowkar](https://github.com/moh-jowkar))
