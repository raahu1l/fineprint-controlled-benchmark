# FinePrint Controlled Benchmark

A controlled GitHub repository created to evaluate [FinePrint](https://github.com/raahu1l/FinePrint), a rule-based software release auditing tool.

## Benchmark Design

- 20 commits across `v1.0.0` and `v1.1.0`.
- 10 seeded file-area and commit-message mismatches.
- 10 correctly described control cases.
- Each commit modifies one file.

## Results

FinePrint detected all 10 seeded mismatches and produced no findings for the 10 control cases.

**Note:** This is a small synthetic benchmark designed to test path-based area classification and keyword matching. It does not measure semantic code understanding.

## Related Project

[FinePrint — Software Release X-ray](https://github.com/raahu1l/FinePrint)