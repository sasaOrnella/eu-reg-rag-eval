# Locked Test 生成与验收规则变更

## ai_act-01 部分候选归档 · 2026-12-08（Asia/Shanghai）

- 所有者批准[归档 16 道候选](../candidates/ai_act_test_ai_act-01_partial_v1/README.md)。Q217（Article-only Multi-hop Low）来源待核，Q219（Mixed Multi-hop High）语义未通过并登记缺口；两行未纳入。AI Act 新增候选累计 16／90。
- 证据台账只计入本次 16 题的用量。冻结 v3.2、精确联合格、正式题库及统计规则不变；所有行仍待人工签认，Locked Test 保持锁定。

## gdpr-05 部分候选归档 · 2026-12-08（Asia/Shanghai）

- 所有者批准[归档 16 道候选](../candidates/gdpr_test_gdpr-05_partial_v1/README.md)。Q197（Article-only Multi-hop High）和 Q200（Mixed Multi-hop High）仍有缺口。GDPR 新增候选累计 88／90。
- 仅计入本次归档题的正证据使用。永久排除、冻结格及统计规则维持原定义。16 行保持人工签认待完成，Locked Test 保持锁定。

## v3.2 · 2026-12-03（Asia/Shanghai）

- 评分前正式采用 [v3.2 协议](expansion_protocol_v3_2.md)、[v3.2 配额](locked_test_quotas_v3_2.json) 及 [v3.2 批次表](locked_test_batch_schedule_v3_2.csv)。gdpr-05 的一个序言数值 Low 格迁移至序言单跳 Low。
- gdpr-04 v7 中 Q185 为条文单跳 Low，只留 Article 26(3)。gdpr-05 将一个条文单跳 Low 调至条文条件 Low。两部法规题量、证据类型边际和分层总量与 v3.1 一致。统计章节与 v3.1 字节相同。
- [gdpr-04 v7](../candidates/gdpr_test_gdpr-04_v7/README.md) 为正式批次。v1–v6 交付、v6 批次归档、原资格审阅及变更记录均保留。待补审计原件的状态记录在协调端。权威证据余额维持原值。

[v3.1 协议](expansion_protocol_v3.md) · [v3.1 配额](locked_test_quotas_v3.json) · [v3.1 批次表](locked_test_batch_schedule_v3_1.csv)

## v3.1 · 2026-11-27

- 保持总量300与 Dev 80／Locked Test 220。根据项目所有者的定向修订，替换原来每法相同的新增联合配额，采用各90题的新题型与精确证据 × High/Low 格。
- 每法拆为五批，每批18题。登记批次 ID、题号范围与逐格累计配额。
- 修改不可回答题规则。每部法规完整队列覆盖四类，数量或细节未规定类最多四题。结构化核对 absence_kind、hard_negative 和查询记录，独立审核其法律语义。
- 校验器支持部分批次、完整90题及全180题。部分批次可载入已通过批次做累计校验。保留既有正证据排除范围，并复核两部法规可用单元的容量。
- Gemini 专用包按 v3.1 重建，内附更新的 SHA256SUMS。既有统计协议段落和冻结配置与 v3.0 相同。

[v3.0 协议](history/v3.0/expansion_protocol_v3.md) · [v3.0 配额](history/v3.0/locked_test_quotas_v3.json) · [v3.0 校验器](history/v3.0/check_locked_test_quotas.py.txt) · [v3.0 证据池核查](history/v3.0/locked_test_evidence_pool_v3.md)
