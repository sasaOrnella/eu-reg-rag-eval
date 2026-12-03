# GDPR Locked Test · Batch `gdpr-04` v5 全批验证报告

- **Batch ID**: `gdpr-04`（Revision `v5`）
- **Protocol Version**: `v3.1-2026-11-27`
- **Question IDs**: `Q175`–`Q192`（共 18 题，无遗漏、无额外题，`split=test`）
- **Verification Status**: **PASS（0 Hard Errors / 0 Overlap Warnings / 8 Soft Length Warnings，均严格低于 600 字符硬上限）**
- **17 Locked Questions Check**: `Q175–Q179, Q181–Q192` 经脚本逐字段比对与 v4 CSV 100% 完全一致。
- **Frozen Input & v1–v4 Integrity**: 全部 7 个冻结输入文件 SHA-256 与 `SHA256SUMS.txt` 100% 一致；v1、v2、v3、v4 原件目录均完整保留未改动。

## 1. 13 个联合配额格核验（High 8 / Low 7 / N/A 3）

| Question type | Positive evidence | Overlap band | Required | Actual | Question IDs | Status |
| --- | --- | --- | ---: | ---: | --- | --- |
| `single_hop` | `article_only` | `high` | 1 | 1 | Q175 | PASS |
| `single_hop` | `article_only` | `low` | 2 | 2 | Q176, Q177 | PASS |
| `single_hop` | `recital_only` | `high` | 1 | 1 | Q178 | PASS |
| `multi_hop` | `article_only` | `high` | 2 | 2 | Q179, Q180 | PASS |
| `multi_hop` | `article_only` | `low` | 2 | 2 | Q181, Q182 | PASS |
| `multi_hop` | `mixed` | `low` | 1 | 1 | Q183 | PASS |
| `conflicting_or_conditional` | `article_only` | `high` | 1 | 1 | Q184 | PASS |
| `conflicting_or_conditional` | `article_only` | `low` | 1 | 1 | Q185 | PASS |
| `conflicting_or_conditional` | `recital_only` | `high` | 1 | 1 | Q186 | PASS |
| `numeric_or_table` | `article_only` | `high` | 1 | 1 | Q187 | PASS |
| `numeric_or_table` | `article_only` | `low` | 1 | 1 | Q188 | PASS |
| `numeric_or_table` | `recital_only` | `high` | 1 | 1 | Q189 | PASS |
| `unanswerable` | `none` | `na` | 3 | 3 | Q190, Q191, Q192 | PASS |
| **Total** | — | **High 8 / Low 7 / N/A 3** | **18** | **18** | **Q175–Q192** | **PASS** |

## 2. 逐题定量指标与引文定位校验

| ID | Status | Type | Evidence Type | Band | Overlap | Q Words | A Words | Span Lengths | Positive Units | Unique Match |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| Q175 | Kept (v4) | `single_hop` | `article_only` | `high` | 0.5385 | 23 | 35 | `[420*]` | `gdpr:art:80` | 1/1 PASS |
| Q176 | Kept (v4) | `single_hop` | `article_only` | `low` | 0.1250 | 22 | 30 | `[280]` | `gdpr:art:50` | 1/1 PASS |
| Q177 | Kept (v4) | `single_hop` | `article_only` | `low` | 0.1053 | 26 | 45 | `[473*]` | `gdpr:art:80` | 1/1 PASS |
| Q178 | Kept (v4) | `single_hop` | `recital_only` | `high` | 0.3846 | 19 | 32 | `[216]` | `gdpr:rec:31` | 1/1 PASS |
| Q179 | Kept (v4) | `multi_hop` | `article_only` | `high` | 0.3750 | 31 | 54 | `[382, 496*]` | `gdpr:art:40`, `gdpr:art:41` | 1/1, 1/1 PASS |
| **Q180** | **Replaced** | `multi_hop` | `article_only` | `high` | 0.5000 | 28 | 43 | `[366, 529*]` | `gdpr:art:24`, `gdpr:art:25` | 1/1, 1/1 PASS |
| Q181 | Kept (v4) | `multi_hop` | `article_only` | `low` | 0.0526 | 30 | 43 | `[448*, 189]` | `gdpr:art:5`, `gdpr:art:89` | 1/1, 1/1 PASS |
| Q182 | Kept (v4) | `multi_hop` | `article_only` | `low` | 0.0588 | 29 | 45 | `[251, 132]` | `gdpr:art:70`, `gdpr:art:76` | 1/1, 1/1 PASS |
| Q183 | Kept (v4) | `multi_hop` | `mixed` | `low` | 0.2222 | 25 | 40 | `[330, 448*]` | `gdpr:art:50`, `gdpr:rec:116` | 1/1, 1/1 PASS |
| Q184 | Kept (v4) | `conflicting_or_conditional` | `article_only` | `high` | 0.5000 | 29 | 51 | `[333, 107]` | `gdpr:art:13` | 1/1, 1/1 PASS |
| Q185 | Kept (v4) | `conflicting_or_conditional` | `article_only` | `low` | 0.2273 | 34 | 42 | `[500*, 196]` | `gdpr:art:26` | 1/1, 1/1 PASS |
| Q186 | Kept (v4) | `conflicting_or_conditional` | `recital_only` | `high` | 0.4167 | 22 | 52 | `[288, 178]` | `gdpr:rec:148` | 1/1, 1/1 PASS |
| Q187 | Kept (v4) | `numeric_or_table` | `article_only` | `high` | 0.5000 | 21 | 22 | `[285]` | `gdpr:art:92` | 1/1 PASS |
| Q188 | Kept (v4) | `numeric_or_table` | `article_only` | `low` | 0.0476 | 38 | 49 | `[542*]` | `gdpr:art:14` | 1/1 PASS |
| Q189 | Kept (v4) | `numeric_or_table` | `recital_only` | `high` | 0.3750 | 25 | 38 | `[248]` | `gdpr:rec:105` | 1/1 PASS |
| Q190 | Kept (v4) | `unanswerable` | `none` | `na` | N/A | 24 | 31 | `[]` | — | PASS |
| Q191 | Kept (v4) | `unanswerable` | `none` | `na` | N/A | 25 | 28 | `[]` | — | PASS |
| Q192 | Kept (v4) | `unanswerable` | `none` | `na` | N/A | 20 | 38 | `[]` | — | PASS |

## 3. 从完整 v5 重新计算的证据余额核验（原始 `evidence_availability.csv`）

| Unit ID | Original Balance | Uses in v5 | Remaining | Used By | Status |
| --- | ---: | ---: | ---: | --- | --- |
| `gdpr:art:5` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:13` | 1 | 1 | 0 | Q184 | PASS |
| `gdpr:art:14` | 1 | 1 | 0 | Q188 | PASS |
| `gdpr:art:24` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:25` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:26` | 1 | 1 | 0 | Q185 | PASS |
| `gdpr:art:40` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:41` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:50` | 2 | 2 | 0 | Q176, Q183 | PASS |
| `gdpr:art:70` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:76` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:80` | 2 | 2 | 0 | Q175, Q177 | PASS |
| `gdpr:art:89` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:92` | 1 | 1 | 0 | Q187 | PASS |
| `gdpr:rec:31` | 2 | 1 | 1 | Q178 | PASS |
| `gdpr:rec:105` | 2 | 1 | 1 | Q189 | PASS |
| `gdpr:rec:116` | 2 | 1 | 1 | Q183 | PASS |
| `gdpr:rec:148` | 2 | 1 | 1 | Q186 | PASS |

## 4. 新 `Q180` 证据删减必要性检查（PASS）

- **删除 `gdpr:art:24(1)`**：仅阅读 `gdpr:art:25(1)` 会看到并列列举的六项考量因素（`the state of the art`、`the cost of implementation`、`nature`、`scope`、`context and purposes`、`risks`），无法判定其中哪两项属于“在一般控制者合规措施考量因素之外的**额外**两项因素”，完整结论无法成立。
- **删除 `gdpr:art:25(1)`**：仅阅读 `gdpr:art:24(1)` 完全不含 `the state of the art` 与 `the cost of implementation` 两项设计数据保护专属考量因素，答案完全无法得出。
- 其余 4 道多跳题（`Q179, Q181, Q182, Q183`）均与已锁定的 v4 版本逐字段一致并通过前轮审阅。

## 5. 其他规则与格式检查

- **R-Q1 无结构编号泄露**: 全部 18 题均无任何 GDPR 条文/序言/章/节/段/点编号。
- **R-Q2 / R-A2 长度规范**: 题干 19–38 词（`[8, 40]`），单句以 `?` 结尾；答案 22–54 词（`<= 60`）。
- **R-Q7 批内去重**: 最大两两内容词 Jaccard 相似度 `0.2143`（远低于 `0.60`）。
- **R-Q8 句式多样性**: 最高首词为 `under`（`4/18 = 22.2%`，严格低于 `30%` 上限）。
- **元数据标签**: 全部 18 题均保留 `GDPR | ... | author:ai | human_review:pending`。
- **禁止项确认**: 未运行 Locked Test 检索或评分；未修改冻结协议、历史题库、证据台账及 v1–v4 原件；未启动 `gdpr-05`。
