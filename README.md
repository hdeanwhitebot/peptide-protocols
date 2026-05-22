# Peptide & Compound Protocol Database

A structured reference database of 180 injectable and oral compounds used in peptide therapy, hormone replacement, weight management, longevity, and clinical research.

## Overview

| Stat | Value |
|------|-------|
| Total compounds | 180 |
| Categories | 15 |
| Data fields | 20 per compound |
| FAQ entries | 1,426 across 180 protocols |
| Searchable questions | 5,134 (questions + variants) |
| Formats | JSON, CSV |
| Source | [Dosi Health](https://heydosi.com) |
| License | CC BY 4.0 |
| Last updated | 2026-05-22 |

## Categories

| Category | Count | Examples |
|----------|-------|----------|
| Hormone Replacement | 33 | Testosterone Cypionate, Estradiol, Levothyroxine, Insulin |
| Anti-Aging & Longevity | 19 | Rapamycin, NAD+, Epitalon, GHK-Cu, NMN |
| Growth Hormone Secretagogues | 17 | HGH, CJC-1295, Ipamorelin, MK-677, Sermorelin |
| Weight Loss / GLP-1 Agonists | 15 | Semaglutide, Tirzepatide, Retatrutide, Liraglutide |
| Immune Support | 15 | Thymosin Alpha-1, LL-37, KPV, VIP |
| Metabolism & Fat Loss | 12 | AOD-9604, 5-Amino-1MQ, MOTS-c, Tesofensine, Metformin |
| Cognitive Enhancement | 12 | Semax, Selank, Dihexa, Noopept, Cerebrolysin |
| Vitamins & Supplements | 10 | B12, Glutathione, L-Carnitine, CoQ10, NMN |
| Sexual Health | 10 | PT-141, Kisspeptin, HCG, Enclomiphene |
| Cosmetic & Skin | 9 | GHK-Cu, Melanotan II, Argireline, Matrixyl 3000 |
| Fertility | 9 | FSH, HMG, Letrozole, Cetrorelix |
| Men's Health | 7 | Finasteride, Dutasteride, Sildenafil, Tadalafil |
| Healing & Recovery | 6 | BPC-157, TB-500 |
| Bone & Joint | 5 | Teriparatide, Denosumab, Abaloparatide |
| Sleep & Recovery | 1 | DSIP |

## Data Fields

Each compound includes:

- **name** — Common name (e.g., "BPC-157")
- **full_name** — Full chemical/descriptive name
- **abbreviations** — Alternative short names
- **brand_names** — Commercial brand names
- **category** — Therapeutic category
- **half_life** — Human-readable half-life (e.g., "~4 hours")
- **half_life_hours** — Numeric half-life in hours
- **storage** — Storage requirements
- **reconstitution** — Reconstitution instructions with concentrations
- **injection_sites** — Recommended injection locations
- **administration_routes** — Routes of administration (subcutaneous, intramuscular, oral, etc.)
- **benefits** — Known therapeutic benefits
- **side_effects** — Documented side effects
- **contraindications** — Contraindications and warnings
- **interactions** — Drug interactions
- **stacking_info** — Common stacking protocols
- **research_links** — Links to published research
- **tags** — Searchable tags
- **faqs** — FAQ variants for GEO (see below)

## FAQ / GEO Data

Each compound includes a `faqs` array designed for **Generative Engine Optimization (GEO)** — structured Q&A content that AI search engines (ChatGPT, Gemini, Perplexity, Claude) can surface directly in answers.

| Stat | Value |
|------|-------|
| Total FAQs | 1,426 across 180 protocols |
| Total searchable questions | 5,134 (questions + natural-language variants) |
| FAQ categories | 10 |

### FAQ Categories

| Category | Description |
|----------|-------------|
| `identity` | What is this compound, what is it used for |
| `dosing` | How much to take, dosing ranges and frequency |
| `duration` | How long to run a cycle, on/off schedules |
| `preparation` | Reconstitution instructions, BAC water ratios |
| `benefits` | Therapeutic benefits and mechanisms |
| `safety` | Side effects, contraindications, warnings |
| `stacking` | Common stacking protocols and synergies |
| `storage` | Storage requirements pre- and post-reconstitution |
| `administration` | Injection sites, routes, subcutaneous vs intramuscular |
| `pharmacology` | Half-life, mechanism of action, pharmacokinetics |

### FAQ Schema

```json
{
  "question": "How do you reconstitute BPC-157?",
  "answer": "Add 2 mL bacteriostatic water to a 5 mg vial for a concentration of 2.5 mg/mL...",
  "variants": [
    "How do I mix BPC-157?",
    "What is the reconstitution protocol for BPC-157?"
  ],
  "category": "preparation"
}
```

The `variants` array contains natural-language rephrasings of the same question. Together, `question` + `variants` give the 5,134 total searchable question strings across the dataset.

## Usage

```python
import json

with open('peptide-protocols.json') as f:
    compounds = json.load(f)

# Find all GLP-1 agonists
glp1 = [c for c in compounds if c['category'] == 'Weight Loss / GLP-1 Agonists']
print(f"{len(glp1)} GLP-1 compounds")

# Get BPC-157 dosing info
bpc = next(c for c in compounds if c['name'] == 'BPC-157')
print(f"Half-life: {bpc['half_life']}")
print(f"Reconstitution: {bpc['reconstitution']}")
```

## About Dosi

[Dosi](https://heydosi.com) is a health tracking application for peptides, TRT, HRT, GLP-1 agonists, nootropics, longevity compounds, and more. The app includes dose logging, pharmacokinetic modeling, a reconstitution calculator, and an AI-powered educational assistant.

- Website: [heydosi.com](https://heydosi.com)
- App Store: [Download on iOS](https://apps.apple.com/app/dosi-health/id6738517498)
- Google Play: [Download on Android](https://play.google.com/store/apps/details?id=com.dosihealth.app)

## Disclaimer

This dataset is for educational and informational purposes only. It is not medical advice. Always consult a qualified healthcare provider before starting any treatment protocol.

## Citation

```bibtex
@dataset{dosi_peptide_protocols_2026,
  title={Peptide & Compound Protocol Database},
  author={Dosi Health},
  year={2026},
  url={https://huggingface.co/datasets/dosi-health/peptide-protocols},
  note={180 compounds across 15 therapeutic categories}
}
```
