# Bookmark Summary 
自动读取 [kohsmemo](https://github.com/leehyon/kohsmemo) 仓库中的书签数据，通过 Jina Reader 获取网页文本内容，再借助大模型生成内容总结。

## Latest 10 Entries

(2026-12-04) [当三台 Mac mini 跑起大模型之后：从部署踩坑理解 Model Infra](202612/2026-12-04-%E5%BD%93%E4%B8%89%E5%8F%B0-mac-mini-%E8%B7%91%E8%B5%B7%E5%A4%A7%E6%A8%A1%E5%9E%8B%E4%B9%8B%E5%90%8E%EF%BC%9A%E4%BB%8E%E9%83%A8%E7%BD%B2%E8%B8%A9%E5%9D%91%E7%90%86%E8%A7%A3-model-infra.md)
- 三台 Mac mini 跑本地大模型：耗时须拆成冷启动、TTFT、TPOT 分别归因；KV Cache 有容量、位置、一致性三类失效，重启只清暂态；Model Infra 是状态系统，调度突破不了长上下文并发的硬件边界。
- Tags: #setup

(2026-12-03) [C++ Needs to Catch Up, and Fast](202612/2026-12-03-c%2B%2B-needs-to-catch-up%2C-and-fast.md)
- C++ 的问题不只是内存安全，而是缺少 Cargo 式包生态、可组合库与渐进标准机制；AI 不能补缺，C++ 正从通用语言退为底层 kernel/ABI。

(2026-12-01) [Self-hosted software development factory](202612/2026-12-01-self-hosted-software-development-factory.md)
- 作者用 Proxmox 搭家庭自托管开发工厂：每项目一 VM，Forgejo 管 issue/CI，tipoca 调度 Claude Code，VLAN 与 agent-vault 隔离，人工审查。

(2026-12-01) [Letter to a junior technical writer](202612/2026-12-01-letter-to-a-junior-technical-writer.md)
- 文章认为 AI 时代技术写作仍值得进入，但初级写作者须从文字执行者转为知识架构师，用作品、观点、人脉和持续学习争取机会，并靠人文训练与社群支持成长。

(2026-11-23) [我的 macOS 与 AI 环境配置偏好](202611/2026-11-23-%E6%88%91%E7%9A%84-macos-%E4%B8%8E-ai-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE%E5%81%8F%E5%A5%BD.md)
- 作者重装 macOS 后整理的精简开发与 AI 环境配置：Ghostty + Zsh、fnm 与 pnpm、Codex 和 Herdr 等 Agent 工具，外加实用小软件，主打少而核心、规避包管理心智负担。

(2026-11-23) [Building Pi With Pi](202611/2026-11-23-building-pi-with-pi.md)
- 文章反思用 Pi 开发 Pi 时，LLM 生成的低质 issue 与过度局部防御的代码会放大维护负担；应只提交亲历事实，优先消灭坏状态，并用 Agent 并行复现而非替代人类协作与上游修复。

(2026-11-23) [Building a Multi-Agent System: 3 Patterns, Explained Simply](202611/2026-11-23-building-a-multi-agent-system-3-patterns%2C-explained-simply.md)
- 先单 agent；只在需不同工具/指令、可并行或需独立测试时拆成 Pipeline、Orchestrator 或 Blackboard，并优先做交接校验、预算与日志等护栏。

(2026-11-23) [Obituaries](202611/2026-11-23-obituaries.md)
- 黄仁勋辞任英伟达 CEO：丑闻只是导火索，真因是他拒绝按芯片管制的要求合规；一人外骨骼式组织、供应链信任与 neocloud 兜底随之动摇，AI 被当作例外技术，美国芯片生态将长期付出代价。

(2026-11-16) [Maker's Schedule, Manager's Schedule](202611/2026-11-16-maker%27s-schedule%2C-manager%27s-schedule.md)
- 文章提出管理者与制造者两种日程：前者以小时排会，后者需半天以上整块时间；会议会切碎制造者时间并重创效率，双方应理解成本并用集中办公时间等机制减少打断。

(2026-11-13) [You’re Not a Better Engineer Because You Type Git Commands by Hand](202611/2026-11-13-you%E2%80%99re-not-a-better-engineer-because-you-type-git-commands-by-hand.md)
- 作者主张把提交信息、PR 描述、注释、命名、Git/Issue 管理和发布检查交给 AI agents；关键不是放弃理解，而是自动化重复执行，把时间留给架构判断、审查与责任。

## Monthly Archive

- [2026-12](202612/monthly-index.md) (4 entries)
- [2026-11](202611/monthly-index.md) (13 entries)
- [2026-10](202610/monthly-index.md) (24 entries)
- [2026-09](202609/monthly-index.md) (10 entries)
- [2026-08](202608/monthly-index.md) (31 entries)
- [2026-07](202607/monthly-index.md) (53 entries)
- [2026-06](202606/monthly-index.md) (68 entries)
- [2026-05](202605/monthly-index.md) (26 entries)
- [2026-04](202604/monthly-index.md) (44 entries)
- [2026-03](202603/monthly-index.md) (82 entries)
