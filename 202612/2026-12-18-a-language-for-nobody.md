# A Language For Nobody
- URL: https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/
- Added: 2026-12-18 02:19:34

## TL;DR
编程语言正从「人写给人用」转向「agent 为 agent 构建」：Rust 成新宠又因编译慢被大量 slopfork，Blood 等新语言由 agent 生成，人类的社区与维护承诺成为最大变量。

## Summary
作者认为编程语言已进入「由 agent 为 agent 构建」的阶段，语言和编译器本身正在变成机器优化的产物；随之而来的是大量 slopfork 和「slop 语言」，人类读者、社区与长期维护承诺则成了悬而未决的问题。

**逻辑脉络**
- 去年 agent 首选 Go，如今转向 Rust：类型系统与借用检查器在运行前提供更多验证。
- 但 Rust 编译慢、磁盘占用高，成为高并发 agent 工作流的痛点，于是 Relax、rustd、blaze、Astral 的 Ohm 等 slopfork 大量出现，Ohm 编译快 2 倍以上、磁盘省一半。
- 下一步是整个语言由 agent 构建：Blood（类型化 effect、代码存在 sqlite、无 unsafe、12 小时内初版、35k commits）已用于替换 fd、du、jq、awk。
- 之所以可行，是因为有代用品（oracle）：用 ripgrep 等参照实现与测试套件做 hillclimbing；agent 还能自建极好的测试套件，例如 Codex 写的 CPython 字节码编译器在 10000 个 PyPI 包上输出一致。
- Astra 类模型生成的代码「对人是客观上的坏代码」，却在 SlopCodeBench 上最好；作者认为这不是训练 bug，而是代码面向 agent 时的既定形态。

**Takeaways**
- Agent 语言的核心目标是可验证性 + token / 编译效率，而非人类可读性。
- 有现成参照实现和测试套件时，重写语言或工具的成本极低。
- 人类社区、带责任感的人与长期维护，是 agent 语言难以复制的部分；Zig 禁 LLM 贡献、Bun 转向 Rust 是分化的信号。
- 自建语言对公司可能划算——只要能迁移出来，但可能变成「只有一个人的语言社区」。
- 人的连接可能从语言 / 框架社区，迁移到聚焦 AI 软件工程的社区。
