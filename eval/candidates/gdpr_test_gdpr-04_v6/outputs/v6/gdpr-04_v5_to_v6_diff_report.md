# GDPR Locked Test · Batch `gdpr-04` v5 → v6 差异报告（含 v1–v6 修订历史）

- **v5 原件（未改动保留）**: `gdpr-04_v5_deliverables/gdpr-04_v5_questions.csv`（SHA-256: `c4155d6a85e5e17d3e6f5e3c4c20b35ce9a006fbe660670aebe8c5053c25bba4`）
- **v6 修订版**: `gdpr-04_v6_deliverables/gdpr-04_v6_questions.csv`（SHA-256: `1292d82eb7a7a5e79db5437accbc13deed2275f1a94db1a6daa1a12043f94622`）
- **变更总览**: 仅修改 `Q180` 的 `question` 字段；`Q180` 的其余 6 个字段（`id, split, type, gold_answer, gold_evidence, notes`）及另外 17 题（`Q175–Q179, Q181–Q192`）的全部 7 个字段均与 v5 逐字段完全一致。

## 1. 唯一字段变更（`Q180.question`）

| 字段 | v5 | v6 |
| --- | --- | --- |
| `Q180.question` | `Beyond the nature, scope, context, purposes, and risks governing general controller measures under the GDPR, what two extra factors must a controller weigh for data protection by design?` | `Compared with the GDPR's general controller measures, which two additional factors must controllers take into account when implementing data protection by design?` |
| 变更原因 | 题干直接列出了 `nature, scope, context, purposes, risks`，泄露了比较基准，导致仅阅读 `gdpr:art:25(1)` 即可得出答案，`gdpr:art:24(1)` 失去必要性。 | 移除题干中的基准因素列表，使解题必须联合比较 `gdpr:art:24(1)` 与 `gdpr:art:25(1)` 方可确定两项新增因素（`the state of the art` 与 `the cost of implementation`）。 |
| 未舍入词汇重合度 | `0.500000`（High） | `0.375000`（`6/16`，High，严格 `≥ 0.30` 且 `≤ 0.60`） |
| 题干词数 | 28 | 22 |

## 2. 未改动字段核验

- `Q180` 的 `id`、`split`、`type`、`gold_answer`、`gold_evidence`、`notes` 与 v5 100% 一致。
- 其余 17 题（`Q175–Q179, Q181–Q192`）全部 7 个 CSV 字段与 v5 100% 一致。

## 3. `gdpr-04` 完整修订历史（v1 → v6）

- **v1**: 初稿 18 题通过程序性校验；审阅锁定 7 题。
- **v2**: 修订 11 题；累计锁定 12 题。
- **v3**: 修订 6 题；累计锁定 15 题。
- **v4**: 替换 3 题；累计锁定 17 题。
- **v5**: 整体替换 `Q180`（`gdpr:art:24(1)` + `gdpr:art:25(1)`）。
- **v6**: 仅按审阅意见替换 `Q180.question` 以消除比较基准泄露，确保 `gdpr:art:24(1)` 与 `gdpr:art:25(1)` 双单元均严格必要，全批复验通过。
