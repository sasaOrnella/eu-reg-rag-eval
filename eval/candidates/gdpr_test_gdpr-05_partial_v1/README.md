# gdpr-05 部分候选归档

2026-12-08（Asia/Shanghai）。所有者批准归档 **16 道候选题**。题目来自已审查的工作版 v1，保留原字段与原题号。Q197、Q200 未纳入。GDPR 新增候选累计 88／90，冻结 v3.2 配额与正式题库保持原样。本次归档不构成 Locked Test 解锁或正式人工逐题签认。16 行均保留 `author:ai | human_review:pending`。

[本批 16 道候选](gdpr-05_partial_v1_questions.csv) · [校验结果](review/validation.txt) · [配额差额](review/quota.csv) · [SHA-256 清单](SHA256SUMS.txt)

| 未纳入题号 | 冻结联合格 | 缺口 |
|---|---|---:|
| Q197 | Multi-hop / Article-only / High | 1 |
| Q200 | Multi-hop / Mixed / High | 1 |

## 来源与状态

- 本批由未验收工作版 v1 按题号筛选，未新增改写。源 CSV SHA-256 为 `0c520265f0368f1f78da0ea7ed6e55afbdc615055a23e18edaacfe7b04938a04`，归档 CSV SHA-256 为 `51059912ab7cd4510519e37ec2c06889dd90108a948564144eea81d160a6bc21`。工作版和完整协调报告留在协调端。
- Q195、Q203、Q209 来自 Gemini 4 Carbon v1。Q196、Q204、Q205、Q208 沿用 Gemini 4 Neon v2。Q193、Q201、Q210 是协调者选题后的 Gemini 4 Neon 隔离撰写。Q194、Q198、Q199、Q202、Q206、Q207 含 Work 受控起草或修订，起草者可见历史，来源登记为非完全盲。原有返工记录继续由协调端保留。
- Q199 的专设独立机关适用点经所有者批准。该单题裁决未改变人工签认标签。
- 批次静态检查通过，16 个题号、23 段唯一引文，High 5、Low 8、N/A 3。13 个冻结格中 11 个精确匹配，其余两格各缺一道。相关单元测试已运行。本次未运行 Locked Test 检索、排序、模型回答或评分。
- [权威证据余额](../../dev_pilot_p1/locked_test_evidence_usage_v3_1.csv) 只计入本次 16 题的 12 次 Article、4 次 Recital 正证据使用，同题同单位计一次。跨批均未超额，126 个永久排除单位不变。历史使用单位由 188 增至 192。GDPR 剩余 Article 17 次、Recital 302 次。历史使用列表仍记录全部已使用单位，共有历史使用不等于永久排除。
