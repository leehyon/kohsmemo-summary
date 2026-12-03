# C++ Needs to Catch Up, and Fast
- URL: https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast
- Added: 2026-12-03 04:59:36

## TL;DR
C++ 的问题不只是内存安全，而是缺少 Cargo 式包生态、可组合库与渐进标准机制；AI 不能补缺，C++ 正从通用语言退为底层 kernel/ABI。

## Summary
作者是 Boost.Beast / JSON / URL 作者、C++ Alliance 主席，却因交付期限把 Runvil 用 Rust 写成：50 天达 45 个 crate、21 万行、3,400 个测试。核心结论：C++ 的危机不只是内存安全，而是缺少可组合库与 Cargo 式包工作流，导致现代栈迁移到别处。

**逻辑脉络**
- 先用 Runvil 说明 Rust 胜在生态：一行接入 MCP，tokio / reqwest / serde 等可组合；C++ 常需 vendoring 与 CMake 手术。
- 再用 MCP / OpenAI / Anthropic SDK 缺席、包管理数据、C++ MCP 库案例证明生态差距。
- 反驳“AI 会救 C++”“C++ 是 AI 语言”：AI 放大生态优势，C++ 在 agent 基准中偏弱，且多守底层 kernel 与 ABI。
- 借 Stroustrup 与 Rust Future / tokio 对比，批评 C++ 标准化淘金热和 P2300 过早冻结，拖累网络与协程。

**底层逻辑**
- 语言竞争力由 time to MVP 决定；包生态、共享词汇类型、可组合性比语法或内存安全更影响采用。
- 标准应只提供编译器窄腰，领域库留在用户空间竞争；C++ 因分发难把 std:: 当唯一渠道，造成未成熟设计被锁进 ABI。

**Takeaways**
- C++ 缺的不是“能不能写”，而是“能否快速组合现成库”。
- SDK 缺席与包管理碎片化互相强化，形成生态负循环。
- AI 编程依赖成熟库；C/C++ 在 agent 基准中表现最差，不能靠 AI 补生态。
- “C++ 是 AI 语言”是错觉：C++ 多在底层 kernel / ABI，上层应用与工具链已转向 Python / Rust / TS。
- 需要 Cargo 式工作流、稳定 ABI 与共享类型，允许库在 std 外演进，避免 P2300 式过早标准化。
