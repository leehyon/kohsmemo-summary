# How to Keep 100,000 Lines of AI-Written Code from Rotting...
- URL: https://www.bestblogs.dev/en/article/3e715b5136
- Added: 2026-12-10 01:41:52

## TL;DR
AI 写十万行代码不腐化的关键，不是更强模型或更长提示词，而是用仓库级确定性闭环防腐：精简 AGENTS.md、双层 pre-push 门禁、异步 ocr 审查、As-Built 活体 Wiki 加单测守门。

## Summary
文章指出，十万行级仓库中 AI 编码助手最大的短板不是模型智商，而是缺少跨会话的长期约束，且面对存量代码总走阻力最小的局部捷径。换更贵模型或反复叮嘱都无效，必须在仓库里建立物理围栏。

**逻辑脉络**
- 先澄清 ECC、SDD、TDD Skill 是上层生成协作层，负责单次提效；AGENTS.md、pre-push 门禁与 docs/ 活体 Wiki 是下层仓库治理底座，负责长期结构下限。
- AGENTS.md 不写正确废话，而是精确到语法结构的禁令；更核心的元规则是：凡能自动判定的边界，当周下沉为编译期、依赖树、ArchUnit、前端 AST 四层门禁。
- pre-push 采用 Agent 钩子与 Git Hook 双层入口，配合 inspect→acknowledge 交叉验真、受影响模块精准测试与缓存，推完再异步拉起 alibaba/open-code-review 做独立审查。
- docs/ 被当作生产资产：固定事实源优先级、As-Built 现行原则、正交专题单一职责、公开区与草稿区隔离，并用 WikiIntegrityTest 守死链与密钥泄露。

**底层逻辑**
- Prompt 是概率性软引导，硬门禁是确定性约束；让模型靠报错反馈自我纠偏，比靠记忆遵守规范可靠。
- 代码产出速度暴涨后，维持系统长期秩序更昂贵，必须把规范、验证、审查和文档焊进基础设施。

**Takeaways**
- 少写鸡汤规则，多写可判定、可执行的语法级禁令。
- 每踩一次坑，就把稳定边界下沉为自动化断路器。
- 推送前先验真再测受影响模块，审查异步化，避免打断心流。
- 文档只描述当前真实实现，并用单测保证可达性与脱敏。
