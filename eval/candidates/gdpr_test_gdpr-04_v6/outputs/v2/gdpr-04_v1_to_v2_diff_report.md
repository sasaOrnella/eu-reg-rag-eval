# GDPR Locked Test · Batch `gdpr-04` v1 → v2 差异报告

- **v1 原件目录（完整未改动保留）**: `gdpr-04_deliverables/gdpr-04_questions.csv`（SHA-256: `c90af9c637ee99555aa287bf811d4ea99638d52fdff6b07a12487a5160096256`）
- **v2 修订目录**: `gdpr-04_v2_deliverables/gdpr-04_v2_questions.csv`（SHA-256: `1acfcf1bc503122b304f8a789fc328fbc81aa994c5318d0da16df484dcd526d7`）
- **变更总览**: 7 题逐字段原样保留（`Q175, Q180, Q181, Q185, Q186, Q189, Q192`），8 题整体更换全新考点（`Q176, Q177, Q179, Q182, Q184, Q187, Q188, Q190`），3 题按质量意见整体重构/替换（`Q178, Q183, Q191`）。所有 18 题均保持原联合配额格不变。

## 1. 逐字段未改动保留的 7 题（Verified Identical to v1）

`Q175`、`Q180`、`Q181`、`Q185`、`Q186`、`Q189`、`Q192` 经自动化逐列比对，全部 7 个 CSV 字段（`id, split, type, question, gold_answer, gold_evidence, notes`）与 v1 完全一致。

## 2. 整体更换考点的 8 题（A 类：跨历史题库实质重复）

| ID | 联合配额格 | v1 原考点与证据 | v2 新考点与证据 | 变更说明 |
| --- | --- | --- | --- | --- |
| **Q176** | `single_hop × article_only × low` | `gdpr:art:76`（EDPB 文件公开适用 Regulation 1049/2001） | `gdpr:art:50`（**bal=2**，委员会与监管机构制定涉第三国/国际组织执法国际合作机制） | 彻底放弃 Art. 76，改用零历史使用的 `gdpr:art:50(a)` |
| **Q177** | `single_hop × article_only × low` | `gdpr:art:71`（EDPB 年度报告三大接收机构） | `gdpr:art:80`（**bal=2**，成员国可授权非营利组织无须数据主体委托独立投诉及寻求司法救济） | 彻底放弃 Art. 71，改用零历史使用的 `gdpr:art:80(2)`（与 Q175 的 Art. 80(1) 资格条件完全独立） |
| **Q179** | `multi_hop × article_only × high` | `gdpr:art:40` + `gdpr:art:93`（行为准则普遍效力适用 Reg 182/2011 Art. 5） | `gdpr:art:40` + `gdpr:art:41`（行为准则须含强制合规监测机制 + 获认可监测机构对违规者暂停/除名并报告主管监管机构） | 彻底移除 Reg 182/2011 Art. 5，改为 Art. 40(4)→Art. 41(4) 合规监测与制裁链 |
| **Q182** | `multi_hop × article_only × low` | `gdpr:art:69` + `gdpr:art:70`（EDPB 不受指示 + 委员会请求建议设时限） | `gdpr:art:47` + `gdpr:art:63`（BCR 批准适用一致性机制所涉协同主体 + 三项法定基线条件） | 彻底放弃 Art. 69/70 组合，改为 Art. 47(1)→Art. 63 一致性机制协同推理 |
| **Q184** | `conflicting_or_conditional × article_only × high` | `gdpr:art:81`（跨成员国平行诉讼中止与放弃管辖条件） | `gdpr:art:49`（法定公共登记簿跨境传输之查阅条件、不得涉及全部数据/整类数据及合法利益登记簿请求人/接收人限制） | 彻底放弃 Art. 81，改为 Art. 49(1)(g)+49(2) 公共登记簿跨境传输条件与限制 |
| **Q187** | `numeric_or_table × article_only × high` | `gdpr:art:96`（旧国际传输协议 `24 May 2016` 截止日） | `gdpr:art:62`（联合行动中主管监管机构 `one month` 未履行邀请/响应义务触发他国临时措施） | 彻底放弃 `24 May 2016`，改为 Art. 62(2)+62(7) 联合行动 `one month` 期限 |
| **Q188** | `numeric_or_table × article_only × low` | `gdpr:art:92`（授权法案 `three months` 异议期及延长 `three months`） | `gdpr:art:99`（GDPR 于欧盟官方公报公布后 `twentieth day` 正式生效） | 彻底放弃授权法案异议期，改为 Art. 99(1) 生效日法定天数（区分于 `25 May 2018` 适用日） |
| **Q190** | `unanswerable × none × na`（`absence_kind:a`） | 网络责任保险要求（`hard_negative:gdpr:art:82`） | 数据中心碳足迹与温室气体排放报告要求（`hard_negative:gdpr:art:35`） | 彻底更换至环境/碳排放报告领域，经双语料检索 0 命中确认真实缺失 |

## 3. 质量修订的 3 题（B 类）

| ID | 联合配额格 | v1 原考点与质量问题 | v2 修订方案与证据 | 修订说明 |
| --- | --- | --- | --- | --- |
| **Q178** | `single_hop × recital_only × high` | `gdpr:rec:91`（单独执业医生/律师处理不构成大规模，易与 Art. 35 一般高风险 DPIA 条件产生过度推断歧义） | `gdpr:rec:31`（**bal=2**，公共机关特定调查披露请求须书面、说明理由、偶发，且不得涉及整个档案系统或导致档案系统互联） | 更换为 100% 无歧义的 Recital-only 独立规则（正文条款无此规定，零历史使用） |
| **Q183** | `multi_hop × mixed × low` | `gdpr:art:25` + `gdpr:rec:78`（默认保护四维度与公共招标机械并列，且邻近历史默认保护考点） | `gdpr:art:50`（**bal=2**）+ `gdpr:rec:116`（**bal=2**）（对第三国执法互助所遵循的对等原则 `reciprocity` + 四项具体互助工具及保障条件） | 更换为单一统一主题（跨国执法互助）的真实 mixed multi-hop，且两单元均为 `bal=2` 零历史使用 |
| **Q191** | `unanswerable × none × na`（`absence_kind:b`） | 虚构“European Data Protection Appeal Panel”（与历史虚构欧洲司法机构题过近） | 虚构“面向定向广告浏览记录的法定个人数据版税（statutory personal data royalty）”（`hard_negative:gdpr:art:82`，`absence_kind:b`） | 更换至完全不同的个人商业收益/版税领域，自然且真实缺失（双语料 0 命中） |
