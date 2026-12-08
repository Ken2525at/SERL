# SERL Dataset

SERL contains English narrative groups for comparing emotional similarity across revisions. Each group includes an original narrative, a version with emotional evidence, a neutral-control version, and two reference texts.

## Data files

Each UTF-8 JSONL file contains one group per line.

- [Training](data/train.jsonl)
- [Development](data/dev.jsonl)
- [Test](data/test.jsonl)

## Fields

| Field | Description |
| --- | --- |
| `id` | Unique group identifier. |
| `split` | Assigned split (`train`, `dev`, or `test`). |
| `scene_category` | Scene label for the group. |
| `original_emotion`, `evidence_emotion` | Emotion labels for the original and evidence-modified narratives. |
| `original_preferred_reference` | Reference expected to be emotionally closer to the original and neutral-control narratives (`A` or `B`). The evidence-modified narrative is expected to favor the other reference. |
| `original_narrative` | Original narrative. |
| `evidence_modified_narrative` | Full narrative with emotional evidence. |
| `neutral_control_narrative` | Full narrative with neutral context. |
| `reference_a`, `reference_b` | Reference texts in their stored order. |
