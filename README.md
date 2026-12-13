# GeoEval-data

Datasets for **GeoEval: Towards Reliable Text-to-Geometric Diagram Generation via Geometric Evaluation and Feedback Optimization** (AAAI 2027).

Code: https://github.com/XiaoJingWeiii/GeoEval

This repository contains the two benchmarks annotated in the unified evaluation language, the conversion rules, and a script that converts new datasets into the unified evaluation language.

| File | Description |
|---|---|
| `GeoIMO150_unified_formal_language.json` | GeoIMO: 150 IMO-level geometry problems (2006–2024) with their unified evaluation language |
| `GeoNF431_unified_formal_language.json` | GeoNF: 431 Chinese geometry problems (with English translations in `real_language_en`) and their unified evaluation language |
| `conversion_rules.json` | Conversion rules: natural language ↔ evaluation language pairs for each of the four modules, plus writing and de-duplication conventions |
| `convert.py` | Conversion script: calls an LLM with `conversion_rules.json` to convert the natural-language problems of a new dataset into the unified evaluation language |

## Example (GeoIMO #1)

```json
{
  "real_language": "Let ABC be a triangle with incentre I. A point P in the interior of the triangle satisfies ∠PBA+∠PCA=∠PBC+∠PCB. ...",
  "formal_language": {
    "Shapes": ["Triangle(A,B,C)"],
    "Relation": ["EqualPoint(I,Incenter(A,B,C))", "Inside(P,A,B,C)"],
    "LengthConstrains": [],
    "AngleConstrains": ["AngleEqual(Add(Angle(P,B,A),Angle(P,C,A)),Add(Angle(P,B,C),Angle(P,C,B)))"]
  }
}
```

## Converting a new dataset into the evaluation language

The input is a JSON list of problems; each entry must contain at least `ID` and `real_language`. The script uses only the Python standard library (Python 3.10+).

```bash
export AIHUBMIX_API_KEY="your_api_key"
python convert.py --model deepseek-v4-pro --input my_problems.json --output MySet_unified_formal_language.json
```

## Citation

```bibtex
@inproceedings{wei2027geoeval,
    title     = {GeoEval: Towards Reliable Text-to-Geometric Diagram Generation via Geometric Evaluation and Feedback Optimization},
    author    = {Wei, Xiaojing and Zhang, Ting and Guo, XiuChen and Huang, Hua},
    booktitle = {The Forty-First AAAI Conference on Artificial Intelligence (AAAI)},
    year      = {2027}
}
```
