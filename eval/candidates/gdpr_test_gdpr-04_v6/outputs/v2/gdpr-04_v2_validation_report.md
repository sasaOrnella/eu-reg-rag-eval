# GDPR Locked Test · Batch `gdpr-04` v2 全批验证报告

- **Batch ID**: `gdpr-04`（Revision `v2`）
- **Protocol Version**: `v3.1-2026-11-27`
- **Question IDs**: `Q175`–`Q192`（共 18 题，无遗漏、无额外题，`split=test`）
- **Verification Status**: **PASS（0 Hard Errors / 0 Overlap Warnings / 6 Soft Length Warnings，均严格低于 600 字符硬上限）**
- **7 Locked Questions Check**: `Q175, Q180, Q181, Q185, Q186, Q189, Q192` 经脚本逐字段比对与 v1 CSV 100% 完全一致。
- **Frozen Input & v1 Integrity**: 全部 7 个冻结输入文件 SHA-256 与 `SHA256SUMS.txt` 100% 一致；v1 原件目录完整保留未改动。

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
| Q175 | Kept (v1) | `single_hop` | `article_only` | `high` | 0.5385 | 23 | 35 | `[420*]` | `gdpr:art:80` | 1/1 PASS |
| Q176 | Replaced | `single_hop` | `article_only` | `low` | 0.1250 | 22 | 30 | `[280]` | `gdpr:art:50` | 1/1 PASS |
| Q177 | Replaced | `single_hop` | `article_only` | `low` | 0.1053 | 26 | 45 | `[473*]` | `gdpr:art:80` | 1/1 PASS |
| Q178 | Replaced | `single_hop` | `recital_only` | `high` | 0.3846 | 19 | 32 | `[216]` | `gdpr:rec:31` | 1/1 PASS |
| Q179 | Replaced | `multi_hop` | `article_only` | `high` | 0.5385 | 24 | 44 | `[382, 496*]` | `gdpr:art:40`, `gdpr:art:41` | 1/1, 1/1 PASS |
| Q180 | Kept (v1) | `multi_hop` | `article_only` | `high` | 0.5294 | 28 | 31 | `[118, 138]` | `gdpr:art:72`, `gdpr:art:74` | 1/1, 1/1 PASS |
| Q181 | Kept (v1) | `multi_hop` | `article_only` | `low` | 0.0526 | 30 | 43 | `[448*, 189]` | `gdpr:art:5`, `gdpr:art:89` | 1/1, 1/1 PASS |
| Q182 | Replaced | `multi_hop` | `article_only` | `low` | 0.1364 | 32 | 45 | `[532*, 257]` | `gdpr:art:47`, `gdpr:art:63` | 1/1, 1/1 PASS |
| Q183 | Replaced | `multi_hop` | `mixed` | `low` | 0.2222 | 25 | 40 | `[330, 448*]` | `gdpr:art:50`, `gdpr:rec:116` | 1/1, 1/1 PASS |
| Q184 | Replaced | `conflicting_or_conditional` | `article_only` | `high` | 0.4000 | 25 | 55 | `[397, 387]` | `gdpr:art:49` | 1/1, 1/1 PASS |
| Q185 | Kept (v1) | `conflicting_or_conditional` | `article_only` | `low` | 0.1333 | 23 | 47 | `[327, 301]` | `gdpr:art:91` | 1/1, 1/1 PASS |
| Q186 | Kept (v1) | `conflicting_or_conditional` | `recital_only` | `high` | 0.4167 | 22 | 52 | `[288, 178]` | `gdpr:rec:148` | 1/1, 1/1 PASS |
| Q187 | Replaced | `numeric_or_table` | `article_only` | `high` | 0.4500 | 29 | 41 | `[274, 320]` | `gdpr:art:62` | 1/1, 1/1 PASS |
| Q188 | Replaced | `numeric_or_table` | `article_only` | `low` | 0.0667 | 20 | 20 | `[143]` | `gdpr:art:99` | 1/1 PASS |
| Q189 | Kept (v1) | `numeric_or_table` | `recital_only` | `high` | 0.3750 | 25 | 38 | `[248]` | `gdpr:rec:105` | 1/1 PASS |
| Q190 | Replaced | `unanswerable` | `none` | `na` | N/A | 22 | 26 | `[]` | — | PASS |
| Q191 | Replaced | `unanswerable` | `none` | `na` | N/A | 25 | 28 | `[]` | — | PASS |
| Q192 | Kept (v1) | `unanswerable` | `none` | `na` | N/A | 20 | 38 | `[]` | — | PASS |

所有 8 道 High 题重合度均位于 `[0.3750, 0.5385]`（**0 处超过 0.60 的重合度警告**），所有 7 道 Low 题均位于 `[0.0526, 0.2222]`。

## 3. 证据余额合规核验（`evidence_availability.csv`）

| Unit ID | Original Balance | Uses in v2 | Remaining | Used By | Status |
| --- | ---: | ---: | ---: | --- | --- |
| `gdpr:art:5` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:40` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:41` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:47` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:49` | 1 | 1 | 0 | Q184 | PASS |
| `gdpr:art:50` | 2 | 2 | 0 | Q176, Q183 | PASS |
| `gdpr:art:62` | 1 | 1 | 0 | Q187 | PASS |
| `gdpr:art:63` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:72` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:74` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:80` | 2 | 2 | 0 | Q175, Q177 | PASS |
| `gdpr:art:89` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:91` | 1 | 1 | 0 | Q185 | PASS |
| `gdpr:art:99` | 1 | 1 | 0 | Q188 | PASS |
| `gdpr:rec:31` | 2 | 1 | 1 | Q178 | PASS |
| `gdpr:rec:105` | 2 | 1 | 1 | Q189 | PASS |
| `gdpr:rec:116` | 2 | 1 | 1 | Q183 | PASS |
| `gdpr:rec:148` | 2 | 1 | 1 | Q186 | PASS |

## 4. Multi-hop 证据必要性消融检查（5/5 PASS）

| ID | Units | Delete Unit 1 -> Missing Conclusion | Delete Unit 2 -> Missing Conclusion | Verdict |
| --- | --- | --- | --- | --- |
| Q179 | `gdpr:art:40`, `gdpr:art:41` | 缺少“行为准则必须包含使获认可机构开展强制合规监测之机制”的法定桥接前提 | 缺少监测机构对违规者可采取暂停或除名等措施并须报告主管监管机构及理由的制裁与通知规则 | PASS |
| Q180 | `gdpr:art:74`, `gdpr:art:72` | 缺少“主席与副主席职责分配载于议事规则”的载体定位（v1 保留） | 缺少“议事规则须由委员会成员三分之二多数通过”的表决门槛（v1 保留） | PASS |
| Q181 | `gdpr:art:5`, `gdpr:art:89` | 缺少“仅为历史研究目的可在满足保障措施前提下延长存储期限”的例外前提（v1 保留） | 缺少“若可不识别数据主体即达成目的则必须采用非识别方式进一步处理”的强制义务（v1 保留） | PASS |
| Q182 | `gdpr:art:47`, `gdpr:art:63` | 缺少“BCR 批准须适用一致性机制及三项法定基线条件”的实体规则 | 缺少“一致性机制要求监管机构之间以及在相关情况下与委员会协同合作”的主体范围 | PASS |
| Q183 | `gdpr:art:50`, `gdpr:rec:116` | 缺少国际互助的四项具体操作工具（通知、投诉转交、调查协助、信息交换）及个人数据/基本权利保障条件 | 缺少“欧盟委员会与监管机构应基于对等原则（reciprocity）与第三国主管机关合作”的序言独有原则 | PASS |

## 5. 其他规则与格式检查

- **R-Q1 无结构编号泄露**: 全部 18 题均无任何条文/序言/章/节/段/点编号。
- **R-Q2 / R-A2 长度规范**: 题干 19–32 词（`[8, 40]`），单句以 `?` 结尾；答案 20–55 词（`<= 60`）。
- **R-Q7 批内去重**: 最大两两内容词 Jaccard 相似度 `0.2143`（远低于 `0.60`）。
- **R-Q8 句式多样性**: 最高首词占比为 `under` / `when`（均 `<= 3/18 = 16.7%`，远低于 `30%`）。
- **R-U1–R-U4 不可回答题**: `Q190`（`absence_kind:a`）、`Q191`（`absence_kind:b`）、`Q192`（`absence_kind:c`），0 道 `kind:d`，均经 `gdpr.jsonl` 与 `ai_act.jsonl` 双语料真实缺失检索，均具合法 `hard_negative`、至少 3 检索变体及至少 3 实际检查单元。
- **元数据标签**: 全部 18 题均保留 `GDPR | ... | author:ai | human_review:pending`。
- **禁止项确认**: 未运行 Locked Test 检索或评分；未修改冻结协议、历史题库、证据台账或 v1 原件；未生成 `gdpr-05`。
