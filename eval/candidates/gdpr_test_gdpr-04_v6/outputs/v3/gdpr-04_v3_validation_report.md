# GDPR Locked Test · Batch `gdpr-04` v3 全批验证报告

- **Batch ID**: `gdpr-04`（Revision `v3`）
- **Protocol Version**: `v3.1-2026-11-27`
- **Question IDs**: `Q175`–`Q192`（共 18 题，无遗漏、无额外题，`split=test`）
- **Verification Status**: **PASS（0 Hard Errors / 0 Overlap Warnings / 7 Soft Length Warnings，均严格低于 600 字符硬上限）**
- **12 Locked Questions Check**: `Q175, Q176, Q177, Q178, Q180, Q181, Q183, Q186, Q187, Q189, Q191, Q192` 经脚本逐字段比对与 v2 CSV 100% 完全一致。
- **Frozen Input & v1/v2 Integrity**: 全部 7 个冻结输入文件 SHA-256 与 `SHA256SUMS.txt` 100% 一致；v1 与 v2 原件目录均完整保留未改动。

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
| Q175 | Kept (v2) | `single_hop` | `article_only` | `high` | 0.5385 | 23 | 35 | `[420*]` | `gdpr:art:80` | 1/1 PASS |
| Q176 | Kept (v2) | `single_hop` | `article_only` | `low` | 0.1250 | 22 | 30 | `[280]` | `gdpr:art:50` | 1/1 PASS |
| Q177 | Kept (v2) | `single_hop` | `article_only` | `low` | 0.1053 | 26 | 45 | `[473*]` | `gdpr:art:80` | 1/1 PASS |
| Q178 | Kept (v2) | `single_hop` | `recital_only` | `high` | 0.3846 | 19 | 32 | `[216]` | `gdpr:rec:31` | 1/1 PASS |
| Q179 | Revised | `multi_hop` | `article_only` | `high` | 0.3750 | 31 | 54 | `[382, 496*]` | `gdpr:art:40`, `gdpr:art:41` | 1/1, 1/1 PASS |
| Q180 | Kept (v2) | `multi_hop` | `article_only` | `high` | 0.5294 | 28 | 31 | `[118, 138]` | `gdpr:art:72`, `gdpr:art:74` | 1/1, 1/1 PASS |
| Q181 | Kept (v2) | `multi_hop` | `article_only` | `low` | 0.0526 | 30 | 43 | `[448*, 189]` | `gdpr:art:5`, `gdpr:art:89` | 1/1, 1/1 PASS |
| Q182 | Replaced | `multi_hop` | `article_only` | `low` | 0.0588 | 29 | 45 | `[251, 132]` | `gdpr:art:70`, `gdpr:art:76` | 1/1, 1/1 PASS |
| Q183 | Kept (v2) | `multi_hop` | `mixed` | `low` | 0.2222 | 25 | 40 | `[330, 448*]` | `gdpr:art:50`, `gdpr:rec:116` | 1/1, 1/1 PASS |
| Q184 | Replaced | `conflicting_or_conditional` | `article_only` | `high` | 0.3158 | 32 | 53 | `[162, 356]` | `gdpr:art:57` | 1/1, 1/1 PASS |
| Q185 | Replaced | `conflicting_or_conditional` | `article_only` | `low` | 0.2273 | 34 | 42 | `[500*, 196]` | `gdpr:art:26` | 1/1, 1/1 PASS |
| Q186 | Kept (v2) | `conflicting_or_conditional` | `recital_only` | `high` | 0.4167 | 22 | 52 | `[288, 178]` | `gdpr:rec:148` | 1/1, 1/1 PASS |
| Q187 | Kept (v2) | `numeric_or_table` | `article_only` | `high` | 0.4500 | 29 | 41 | `[274, 320]` | `gdpr:art:62` | 1/1, 1/1 PASS |
| Q188 | Replaced | `numeric_or_table` | `article_only` | `low` | 0.0476 | 38 | 49 | `[542*]` | `gdpr:art:14` | 1/1 PASS |
| Q189 | Kept (v2) | `numeric_or_table` | `recital_only` | `high` | 0.3750 | 25 | 38 | `[248]` | `gdpr:rec:105` | 1/1 PASS |
| Q190 | Replaced | `unanswerable` | `none` | `na` | N/A | 24 | 31 | `[]` | — | PASS |
| Q191 | Kept (v2) | `unanswerable` | `none` | `na` | N/A | 25 | 28 | `[]` | — | PASS |
| Q192 | Kept (v2) | `unanswerable` | `none` | `na` | N/A | 20 | 38 | `[]` | — | PASS |

所有 8 道 High 题重合度均位于 `[0.3158, 0.5385]`（**0 处超过 0.60 的重合度警告**），所有 7 道 Low 题均位于 `[0.0476, 0.2273]`。

## 3. 证据余额合规核验（`evidence_availability.csv`）

| Unit ID | Original Balance | Uses in v3 | Remaining | Used By | Status |
| --- | ---: | ---: | ---: | --- | --- |
| `gdpr:art:5` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:14` | 1 | 1 | 0 | Q188 | PASS |
| `gdpr:art:26` | 1 | 1 | 0 | Q185 | PASS |
| `gdpr:art:40` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:41` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:50` | 2 | 2 | 0 | Q176, Q183 | PASS |
| `gdpr:art:57` | 1 | 1 | 0 | Q184 | PASS |
| `gdpr:art:62` | 1 | 1 | 0 | Q187 | PASS |
| `gdpr:art:70` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:72` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:74` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:76` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:80` | 2 | 2 | 0 | Q175, Q177 | PASS |
| `gdpr:art:89` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:rec:31` | 2 | 1 | 1 | Q178 | PASS |
| `gdpr:rec:105` | 2 | 1 | 1 | Q189 | PASS |
| `gdpr:rec:116` | 2 | 1 | 1 | Q183 | PASS |
| `gdpr:rec:148` | 2 | 1 | 1 | Q186 | PASS |

## 4. Multi-hop 证据必要性消融检查（5/5 PASS）

| ID | Units | Delete Unit 1 -> Missing Conclusion | Delete Unit 2 -> Missing Conclusion | Verdict |
| --- | --- | --- | --- | --- |
| **Q179** | `gdpr:art:40`, `gdpr:art:41` | 无法回答行为准则必须建立何种合规监测机制（使获认可机构开展强制合规监测且不影响主管监管机构职权） | 无法回答违规发生时监测机构须在适当保障下采取适当行动（可能包括暂停或除名）及向主管监管机构报告行动与理由 | PASS |
| Q180 | `gdpr:art:74`, `gdpr:art:72` | 缺少职责分配载于议事规则（v2 保留） | 缺少议事规则须三分之二多数通过（v2 保留） | PASS |
| Q181 | `gdpr:art:5`, `gdpr:art:89` | 缺少历史研究延长存储期限例外前提（v2 保留） | 缺少可不识别即达成目的时须非识别处理之义务（v2 保留） | PASS |
| **Q182** | `gdpr:art:70`, `gdpr:art:76` | 无法回答 EDPB 咨询利益相关方、给予合理评议期及公开咨询结果（不影响保密规则）之义务 | 无法回答 EDPB 讨论在委员会认为必要时依议事规则予以保密的条件 | PASS |
| Q183 | `gdpr:art:50`, `gdpr:rec:116` | 缺少四项互助工具及保障条件（v2 保留） | 缺少对等原则 `reciprocity`（v2 保留） | PASS |

## 5. 其他规则与格式检查

- **R-Q1 无结构编号泄露**: 全部 18 题均无任何 GDPR 条文/序言/章/节/段/点编号。
- **R-Q2 / R-A2 长度规范**: 题干 19–38 词（`[8, 40]`），单句以 `?` 结尾；答案 28–54 词（`<= 60`）。
- **R-Q7 批内去重**: 最大两两内容词 Jaccard 相似度 `0.2143`（远低于 `0.60`）。
- **R-Q8 句式多样性**: 最高首词占比 `4/18 = 22.2%`（低于 `30%` 上限）。
- **R-U1–R-U4 不可回答题**: `Q190`（`absence_kind:a`）、`Q191`（`absence_kind:b`）、`Q192`（`absence_kind:c`），0 道 `kind:d`，均经 `gdpr.jsonl` 与 `ai_act.jsonl` 双语料真实缺失检索，具合法 `hard_negative`、至少 3 检索变体与至少 3 实际检查单元。
- **元数据标签**: 全部 18 题均保留 `GDPR | ... | author:ai | human_review:pending`。
- **禁止项确认**: 未运行 Locked Test 检索或评分；未修改冻结协议、历史题库、证据台账及 v1/v2 原件；未启动 `gdpr-05`。
