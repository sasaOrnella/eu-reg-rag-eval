# GDPR Locked Test · Batch `gdpr-04` v4 → v5 差异报告（含 v1–v5 修订历史）

- **v1 原件（未改动保留）**: `gdpr-04_deliverables/gdpr-04_questions.csv`（SHA-256: `c90af9c637ee99555aa287bf811d4ea99638d52fdff6b07a12487a5160096256`）
- **v2 原件（未改动保留）**: `gdpr-04_v2_deliverables/gdpr-04_v2_questions.csv`（SHA-256: `1acfcf1bc503122b304f8a789fc328fbc81aa994c5318d0da16df484dcd526d7`）
- **v3 原件（未改动保留）**: `gdpr-04_v3_deliverables/gdpr-04_v3_questions.csv`（SHA-256: `43ed0575800c45477636f801fb4d1569c8a40b2f6a1d1263782b92f1949b6bdb`）
- **v4 原件（未改动保留）**: `gdpr-04_v4_deliverables/gdpr-04_v4_questions.csv`（SHA-256: `4a3e2d0ee99281aeca25bcff1f5327d99058ff71d68e9164db2099db2f1f1499`）
- **v5 修订版**: `gdpr-04_v5_deliverables/gdpr-04_v5_questions.csv`（SHA-256: `c4155d6a85e5e17d3e6f5e3c4c20b35ce9a006fbe660670aebe8c5053c25bba4`）
- **变更总览**: 17 题逐字段原样保留自 v4（`Q175–Q179, Q181–Q192`）；**仅整体替换 `Q180`**。全部 13 个联合配额格精确保持不变（**High 8 / Low 7 / N/A 3**）。

## 1. 逐字段未改动保留的 17 题（Verified Identical to v4）

`Q175`、`Q176`、`Q177`、`Q178`、`Q179`、`Q181`、`Q182`、`Q183`、`Q184`、`Q185`、`Q186`、`Q187`、`Q188`、`Q189`、`Q190`、`Q191`、`Q192` 经脚本逐列比对，全部 7 个 CSV 字段与 v4 完全一致。

## 2. 唯一替换题 `Q180`（v4 → v5）

| 项目 | v4（已彻底放弃） | v5（全新联合推理多跳） |
| --- | --- | --- |
| **配额格** | `multi_hop × article_only × high` | `multi_hop × article_only × high`（保持不变） |
| **证据单元** | `gdpr:art:48` + `gdpr:art:44` | `gdpr:art:24` + `gdpr:art:25` |
| **核心考点** | 第三国法院披露裁决的国际协定条件 + 后续再传输遵守第五章（与历史外国法院裁决考点重复，且 `makes enforceable` 存在必要条件误述为充分条件风险） | **联合对比推理**：在控制者一般合规技术与组织措施所须考虑的处理性质、范围、背景、目的及风险（Art. 24(1)）之外，实施“设计数据保护（data protection by design）”技术与组织措施还必须**额外考虑哪两项法定因素**（Art. 25(1)：`the state of the art` 与 `the cost of implementation`） |
| **联合推理必要性** | 存在拼接嫌疑 | **严格集合差推理**：单一信息需求（“额外哪两项因素”），删除 `gdpr:art:24(1)` 无法判定 Art. 25(1) 所列六项因素中哪两项属额外新增；删除 `gdpr:art:25(1)` 则完全不包含这两项因素 |
| **指标** | `ov=0.5000`, `QW=30`, `AW=53` | `ov=0.5000`, `QW=28`, `AW=43`, `lens=[366, 529]` |

## 3. `gdpr-04` 完整修订历史（v1 → v2 → v3 → v4 → v5）

- **v1**: 初稿 18 题通过程序性校验；独立审阅锁定 7 题，退回 11 题。
- **v2**: 保留 7 题并修订 11 题；第二轮审阅累计锁定 12 题，退回 6 题。
- **v3**: 保留 12 题并修订 6 题；第三轮审阅累计锁定 15 题，退回 3 题。
- **v4**: 保留 15 题并替换 3 题；第四轮审阅累计锁定 17 题，仅退回 `Q180`。
- **v5**: 保留 17 题与 v4 逐字段一致，仅整体替换 `Q180`（采用 `gdpr:art:24(1)` + `gdpr:art:25(1)` 联合比较推理），全批通过 0 硬错误、0 重合度警告复验，交回独立审阅。
