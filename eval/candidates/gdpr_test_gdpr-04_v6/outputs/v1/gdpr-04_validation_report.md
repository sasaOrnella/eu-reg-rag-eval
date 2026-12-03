# GDPR Locked Test · Batch `gdpr-04` 全批验证报告

- **Batch ID**: `gdpr-04`
- **Protocol Version**: `v3.1-2026-11-27`
- **Question IDs**: `Q175`–`Q192`（共 18 题，无遗漏、无额外题，`split=test`）
- **Verification Status**: **PASS（0 Errors / 3 Soft Length Warnings，均严格满足 600 字符硬上限）**
- **Frozen Input Integrity**: 全部 7 个输入文件经 SHA-256 校验与 `SHA256SUMS.txt` 100% 一致，未对冻结协议或源语料做任何修改。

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

所有正证据引文均直接提取自冻结的 `data/processed/gdpr.jsonl`，经逐字精确匹配验证在各自所属单元内**唯一出现（count = 1）**。

| ID | Type | Evidence Type | Band | Overlap | Q Words | A Words | Span Lengths (chars) | Positive Units | Unique Match |
| --- | --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| Q175 | `single_hop` | `article_only` | `high` | 0.5385 | 23 | 35 | `[420]`* | `gdpr:art:80` | 1/1 PASS |
| Q176 | `single_hop` | `article_only` | `low` | 0.2000 | 20 | 31 | `[204]` | `gdpr:art:76` | 1/1 PASS |
| Q177 | `single_hop` | `article_only` | `low` | 0.2500 | 18 | 20 | `[316]` | `gdpr:art:71` | 1/1 PASS |
| Q178 | `single_hop` | `recital_only` | `high` | 0.5385 | 21 | 33 | `[291]` | `gdpr:rec:91` | 1/1 PASS |
| Q179 | `multi_hop` | `article_only` | `high` | 0.5294 | 23 | 36 | `[324, 99]` | `gdpr:art:40`, `gdpr:art:93` | 1/1, 1/1 PASS |
| Q180 | `multi_hop` | `article_only` | `high` | 0.5294 | 28 | 31 | `[118, 138]` | `gdpr:art:74`, `gdpr:art:72` | 1/1, 1/1 PASS |
| Q181 | `multi_hop` | `article_only` | `low` | 0.0526 | 30 | 43 | `[448*, 189]` | `gdpr:art:5`, `gdpr:art:89` | 1/1, 1/1 PASS |
| Q182 | `multi_hop` | `article_only` | `low` | 0.0556 | 28 | 36 | `[243, 132]` | `gdpr:art:69`, `gdpr:art:70` | 1/1, 1/1 PASS |
| Q183 | `multi_hop` | `mixed` | `low` | 0.2353 | 29 | 41 | `[363, 132]` | `gdpr:art:25`, `gdpr:rec:78` | 1/1, 1/1 PASS |
| Q184 | `conflicting_or_conditional` | `article_only` | `high` | 0.4211 | 27 | 47 | `[244, 293]` | `gdpr:art:81` | 1/1, 1/1 PASS |
| Q185 | `conflicting_or_conditional` | `article_only` | `low` | 0.1333 | 23 | 47 | `[327, 301]` | `gdpr:art:91` | 1/1, 1/1 PASS |
| Q186 | `conflicting_or_conditional` | `recital_only` | `high` | 0.4167 | 22 | 52 | `[288, 178]` | `gdpr:rec:148` | 1/1, 1/1 PASS |
| Q187 | `numeric_or_table` | `article_only` | `high` | 0.4706 | 23 | 36 | `[298]` | `gdpr:art:96` | 1/1 PASS |
| Q188 | `numeric_or_table` | `article_only` | `low` | 0.1000 | 34 | 41 | `[537]`* | `gdpr:art:92` | 1/1 PASS |
| Q189 | `numeric_or_table` | `recital_only` | `high` | 0.3750 | 25 | 38 | `[248]` | `gdpr:rec:105` | 1/1 PASS |
| Q190 | `unanswerable` | `none` | `na` | N/A | 20 | 25 | `[]` | — | PASS |
| Q191 | `unanswerable` | `none` | `na` | N/A | 26 | 22 | `[]` | — | PASS |
| Q192 | `unanswerable` | `none` | `na` | N/A | 20 | 38 | `[]` | — | PASS |

`*` 标注的 3 条引文长度处于 `(400, 600]` 软警告区间（远低于 600 硬上限），保留完整法定子句以满足 R-E1 充分性与条件完整性。所有 8 道 High 题的词面重合度均处于 `[0.3750, 0.5385]`，**无任何超过 0.60 的重合度警告**；所有 7 道 Low 题均处于 `[0.0526, 0.2500]`。

## 3. 证据余额合规核验（`evidence_availability.csv`）

所有正证据单元使用次数均严格不超过 `positive_uses_remaining`（余额 0 单元使用次数为 0；同一题引用同一单元多段仅计 1 次）：

| Unit ID | Balance Before Batch | Uses in `gdpr-04` | Remaining After Batch | Used By | Status |
| --- | ---: | ---: | ---: | --- | --- |
| `gdpr:art:5` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:25` | 1 | 1 | 0 | Q183 | PASS |
| `gdpr:art:40` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:69` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:70` | 1 | 1 | 0 | Q182 | PASS |
| `gdpr:art:71` | 1 | 1 | 0 | Q177 | PASS |
| `gdpr:art:72` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:74` | 1 | 1 | 0 | Q180 | PASS |
| `gdpr:art:76` | 1 | 1 | 0 | Q176 | PASS |
| `gdpr:art:80` | 2 | 1 | 1 | Q175 | PASS |
| `gdpr:art:81` | 1 | 1 | 0 | Q184 | PASS |
| `gdpr:art:89` | 1 | 1 | 0 | Q181 | PASS |
| `gdpr:art:91` | 1 | 1 | 0 | Q185 | PASS |
| `gdpr:art:92` | 1 | 1 | 0 | Q188 | PASS |
| `gdpr:art:93` | 1 | 1 | 0 | Q179 | PASS |
| `gdpr:art:96` | 1 | 1 | 0 | Q187 | PASS |
| `gdpr:rec:78` | 2 | 1 | 1 | Q183 | PASS |
| `gdpr:rec:91` | 2 | 1 | 1 | Q178 | PASS |
| `gdpr:rec:105` | 2 | 1 | 1 | Q189 | PASS |
| `gdpr:rec:148` | 2 | 1 | 1 | Q186 | PASS |

## 4. Multi-hop 证据必要性消融检查（5/5 PASS）

| ID | Units | Delete Unit 1 -> Missing Conclusion | Delete Unit 2 -> Missing Conclusion | Verdict |
| --- | --- | --- | --- | --- |
| Q179 | `gdpr:art:40`, `gdpr:art:93` | 缺少“委员会通过实施法案赋予已批准行为准则欧盟范围普遍效力须适用第 93(2) 条审查程序”的桥接前提 | 缺少第 93(2) 条指向的实体程序条款（Regulation (EU) No 182/2011 第 5 条） | PASS |
| Q180 | `gdpr:art:74`, `gdpr:art:72` | 缺少“主席与副主席职责分配由委员会在其议事规则（rules of procedure）中规定”的载体定位 | 缺少“议事规则须由委员会成员三分之二多数（two-thirds majority）通过”的表决门槛 | PASS |
| Q181 | `gdpr:art:5`, `gdpr:art:89` | 缺少“仅为历史研究目的可在满足第 89(1) 条保障措施前提下延长存储期限”的例外前提 | 缺少“若不识别数据主体即可实现该目的则必须以非识别方式进一步处理”的强制约束 | PASS |
| Q182 | `gdpr:art:69`, `gdpr:art:70` | 缺少“EDPB 独立履职不受任何外部指示，但不影响委员会依据第 70(2) 条提出的建议请求”的规范衔接 | 缺少“委员会请求建议时可根据紧急程度指定时限（time limit）”的排期权限 | PASS |
| Q183 | `gdpr:art:25`, `gdpr:rec:78` | 缺少默认数据保护义务涵盖的四个具体维度（收集量、处理范围、存储期、可访问性） | 缺少“设计与默认数据保护原则亦应在公共招标（public tenders）背景下予以考虑”的序言独有说明 | PASS |

## 5. 其他规则与格式检查

- **R-Q1 无结构编号泄露**: 全部 18 题均无 GDPR 条/序言/章/节/段/点编号（`Q179` 中 `Regulation (EU) No 182/2011` 为欧盟外部法规名称而非 GDPR 内部结构引用）。
- **R-Q2 题干规范**: 全部 18 题为单句英文问句，以 `?` 结尾，词数 18–34 词（严格位于 `[8, 40]`）。
- **R-Q7 批内去重**: 18 题两两内容词 Jaccard 相似度最大值为 `0.2400`（远低于 `0.60` 警告阈值）。
- **R-Q8 句式多样性**: 最高首词占比为 `which`（3/18 = `16.7%`，远低于 `30%` 上限）。
- **R-A2 答案长度**: 全部 18 题答案词数 20–52 词（严格不超过 60 词）。
- **R-U1–R-U4 不可回答题**: 3 题分别覆盖 `absence_kind:a`（Q190）、`absence_kind:b`（Q191）、`absence_kind:c`（Q192），未使用任何 `kind:d`；均在 `gdpr.jsonl` 与 `ai_act.jsonl` 双语料完成真实缺失检索验证，均含合法 `hard_negative`、至少 3 个检索变体及至少 3 个实际检查单元，无违禁提示词。
- **元数据标签**: 全部 18 题 `notes` 均以 `GDPR | ` 开头并完整保留独立的 `author:ai` 与 `human_review:pending`。
- **禁止项确认**: 未运行 Locked Test 检索或评分；未生成 `gdpr-05`；未修改任何冻结协议或源语料文件。
