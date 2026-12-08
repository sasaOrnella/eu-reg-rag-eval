# ai_act-01 部分候选归档

2026-12-08（Asia/Shanghai）。所有者批准归档 16 道已通过协调端 AI 语义审核的候选（Q211–Q228 中除下表两题）。保留原题号、字段和 `author:ai | human_review:pending` 标签。此归档不等于正式纳入确认性题库、人工签认或解锁 Locked Test；冻结 v3.2 协议、配额和正式题库原样保留。

[候选 CSV](ai_act-01_partial_v1_questions.csv) · [静态校验](review/validation.txt) · [联合格差额](review/quota.csv) · [SHA-256 校验清单](SHA256SUMS.txt)

| 未纳入 | 冻结联合格 | 当前状态 |
|---|---|---|
| Q217 | Multi-hop / Article-only / Low | 来源待核，暂不计入（该格暂缺 1） |
| Q219 | Multi-hop / Mixed / High | 语义未通过，登记缺口 1 |

- Q211、Q213、Q224–Q228 保留首轮原字段；其余九题取自隔离回件终稿。两道未纳入题及其审核记录仅留私有协调端。未采用误发审核报告后生成的返工稿。
- 静态检查通过：16 个题号、20 段唯一可定位引文，High 5／Low 9／不可回答 2；13 个非零联合格中 11 格精确匹配，另 2 格各缺 1 道。未运行检索、排序、模型回答或评分。
- [权威证据余额](../../dev_pilot_p1/locked_test_evidence_usage_v3_1.csv) 只计入本次归档行：12 次 Article、4 次 Recital，单题同一单位按一次计。126 个永久排除单位不变。AI Act 暂余 Article 116 次、Recital 332 次。历史用量清单不等于永久排除。
