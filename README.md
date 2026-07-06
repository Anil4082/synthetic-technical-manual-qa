# Synthetic Technical Manual Troubleshooting QA

This repository documents a freshly generated synthetic dataset for technical-manual troubleshooting question answering.

The dataset contains fictional device families, device types, model identifiers, diagnostic fault codes, components, service-manual passages, technician questions, and short corrective answers. It is designed for NLP answer generation and troubleshooting QA experiments.

## Dataset Files

- `technical_manual_qa.jsonl` — synthetic troubleshooting QA records, one JSON object per line.
- `provenance.md` — generation and provenance note.
- `LICENSE` — Apache License 2.0.

## Fields

| Field | Type | Description |
|---|---|---|
| id | string | Unique identifier for each synthetic troubleshooting example |
| device_family | string | Fictional product family name |
| device_type | string | Type of device, such as scanner, inverter, purifier, or service lift |
| model | string | Synthetic device model identifier |
| fault_code | string | Synthetic diagnostic or fault code |
| component | string | Device component associated with the issue |
| context | text | Synthetic service-manual passage containing troubleshooting information |
| question | text | Technician question based on the service-manual passage |
| answer | text | Correct short troubleshooting action supported by the passage |

## Provenance

All rows are synthetic and generated from controlled templates over fictional devices, components, symptoms, fault codes, operating conditions, and repair procedures.

No SQuAD examples, public benchmark test splits, real proprietary manuals, or external answer databases are used.

## Intended Use

This dataset is intended for NLP question answering, answer generation, span selection, and technical-support retrieval experiments.

A typical task is to read a synthetic service-manual passage and answer a technician question with the short corrective action supported by the passage.

## License

Apache License 2.0.
