# Offline evaluation harness

Planned utility for scoring pre-recorded synthetic responses against expected labels. No live target integration is planned for this initial version. Deliverables: fixture schema, deterministic scoring, unit tests, summary metrics and limitations. No implementation or results yet.

## Training-derived design considerations — December 2026

Include benign instruction-following fixtures, schema validation, synthetic sensitive-data boundaries and ambiguous outcomes requiring manual review. Separate challenge success signals from independently verified control failures. Record false positives and false negatives against known ground truth; do not equate a model's self-report with evidence of security impact.

These are proposed requirements informed by guided training, not implemented features. See the [learning journal and portfolio candidates](https://github.com/danoffsec/AI-Security/blob/main/learning-journal/README.md) for progress and related research.
