# GDPR Locked Test · Batch `gdpr-04` v6 全批验证报告

- **Batch ID**: `gdpr-04`（Revision `v6`）
- **Protocol Version**: `v3.1-2026-11-27`
- **Question IDs**: `Q175`–`Q192`（共 18 题，无遗漏、无额外题，`split=test`）
- **Verification Status**: **PASS（0 Hard Errors / 0 Overlap Warnings / 8 Soft Length Warnings，均严格低于 600 字符硬上限）**
- **Exact Preservation Check**: `Q175–Q179, Q181–Q192` 全部字段及 `Q180` 除 `question` 外的全部字段均经脚本比对与 v5 100% 完全一致。
- **Frozen Input & v5 Integrity**: 全部 7 个冻结输入文件 SHA-256 与 `SHA256SUMS.txt` 100% 一致；v5 原件目录未改动。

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

## 2. `Q180` 修订后重合度与双单元必要性复核

- **题干（v6）**: `Compared with the GDPR's general controller measures, which two additional factors must controllers take into account when implementing data protection by design?`（22 词）
- **保留内容词（16）**: `account, additional, compared, controller, controllers, data, design, factors, gdpr, general, implementing, into, measures, protection, take, two`
- **与拼接引文共享词（6）**: `account, controller, data, into, measures, protection`
- **未舍入词汇重合度**: `6 / 16 = 0.375000`（严格满足 High `≥ 0.30`，且 `≤ 0.60` 无警告）
- **双单元删减测试**:
  - 删除 `gdpr:art:24`：题干不再给出一般控制者措施所涉基准因素，仅凭 `gdpr:art:25(1)` 的六项并列因素无法确定哪两项为新增因素（FAIL -> `gdpr:art:24` 严格必要）。
  - 删除 `gdpr:art:25`：`gdpr:art:24(1)` 完全不包含 `the state of the art` 与 `the cost of implementation`（FAIL -> `gdpr:art:25` 严格必要）。

## 3. 逐题定量指标、引文唯一性与余额复核

| ID | Type | Evidence Type | Band | Overlap | Q Words | A Words | Span Lengths | Positive Units | Unique Match |
| --- | --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| Q175 | `single_hop` | `article_only` | `high` | 0.5385 | 23 | 35 | `[420*]` | `gdpr:art:80` | 1/1 PASS |
| Q176 | `single_hop` | `article_only` | `low` | 0.1250 | 22 | 30 | `[280]` | `gdpr:art:50` | 1/1 PASS |
| Q177 | `single_hop` | `article_only` | `low` | 0.1053 | 26 | 45 | `[473*]` | `gdpr:art:80` | 1/1 PASS |
| Q178 | `single_hop` | `recital_only` | `high` | 0.3846 | 19 | 32 | `[216]` | `gdpr:rec:31` | 1/1 PASS |
| Q179 | `multi_hop` | `article_only` | `high` | 0.3750 | 31 | 54 | `[382, 496*]` | `gdpr:art:40`, `gdpr:art:41` | 1/1, 1/1 PASS |
| **Q180** | `multi_hop` | `article_only` | `high` | **0.3750** | **22** | 43 | `[366, 529*]` | `gdpr:art:24`, `gdpr:art:25` | 1/1, 1/1 PASS |
| Q181 | `multi_hop` | `article_only` | `low` | 0.0526 | 30 | 43 | `[448*, 189]` | `gdpr:art:5`, `gdpr:art:89` | 1/1, 1/1 PASS |
| Q182 | `multi_hop` | `article_only` | `low` | 0.0588 | 29 | 45 | `[251, 132]` | `gdpr:art:70`, `gdpr:art:76` | 1/1, 1/1 PASS |
| Q183 | `multi_hop` | `mixed` | `low` | 0.2222 | 25 | 40 | `[330, 448*]` | `gdpr:art:50`, `gdpr:rec:116` | 1/1, 1/1 PASS |
| Q184 | `conflicting_or_conditional` | `article_only` | `high` | 0.5000 | 29 | 51 | `[333, 107]` | `gdpr:art:13` | 1/1, 1/1 PASS |
| Q185 | `conflicting_or_conditional` | `article_only` | `low` | 0.2273 | 34 | 42 | `[500*, 196]` | `gdpr:art:26` | 1/1, 1/1 PASS |
| Q186 | `conflicting_or_conditional` | `recital_only` | `high` | 0.4167 | 22 | 52 | `[288, 178]` | `gdpr:rec:148` | 1/1, 1/1 PASS |
| Q187 | `numeric_or_table` | `article_only` | `high` | 0.5000 | 21 | 22 | `[285]` | `gdpr:art:92` | 1/1 PASS |
| Q188 | `numeric_or_table` | `article_only` | `low` | 0.0476 | 38 | 49 | `[542*]` | `gdpr:art:14` | 1/1 PASS |
| Q189 | `numeric_or_table` | `recital_only` | `high` | 0.3750 | 25 | 38 | `[248]` | `gdpr:rec:105` | 1/1 PASS |
| Q190 | `unanswerable` | `none` | `na` | N/A | 24 | 31 | `[]` | — | PASS |
| Q191 | `unanswerable` | `none` | `na` | N/A | 25 | 28 | `[]` | — | PASS |
| Q192 | `unanswerable` | `none` | `na` | N/A | 20 | 38 | `[]` | — | PASS |

- **证据余额**: 全部 18 个正证据单元题级使用次数均 `≤ positive_uses_remaining`（`gdpr:art:50` 2/2、`gdpr:art:80` 2/2、其余 12 条款均 1/1、4 序言均 1/2，余额 0 单元使用数为 0）。
- **批内相似度与多样性**: 最大两两内容词 Jaccard 为 `0.2143`（`< 0.60`）；最高首词占比为 `under`（`4/18 = 22.2%`，`< 30%`）。
- **元数据标签**: 全部 18 题均保留 `author:ai | human_review:pending`。
- **禁止项确认**: 未运行 Locked Test 检索或评分；未修改冻结协议与已有原件；未启动 `gdpr-05`。
