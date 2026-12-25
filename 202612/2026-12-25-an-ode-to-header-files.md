# An Ode to Header Files
- URL: https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html
- Added: 2026-12-25 02:47:14

## TL;DR
头文件的技术使命已终结，但其接口 / 实现分离的工程价值仍值得现代语言继承：作者设想由编译器自动生成只含公共 API 与 ABI 的模块化文件，让 API 契约可见、可 diff、可版本化。

## Summary
作者认为，C/C++ 头文件虽在其原初的编译器技术目的上已被现代语言取代，但“把公共 API 声明抽到单独文件”这一做法是对抗复杂度的良方，值得现代语言以新形式继承。他设想由编译器自动生成只含公共 API / ABI 声明、不含任何实现细节的头文件。

**底层逻辑**
- 接口与实现的分离是拆解复杂度、让模块可独立实现 / 测试 / 演化的首要工具。
- 机器已不需要头文件，但人需要：把契约显式写进源代码，可 diff、可 blame、可评审。
- 保证 API 稳定应是工具的责任，而非要求人时刻勤勉。

**逻辑脉络**
- 提出两条现代化改造：放弃文本包含（采用 C++20 modules 式的卫生模块机制）；头文件只含公开 API。
- 设想编译器生成 `*.api.*`（声明 + 文档注释）与 `*.abi.*`（layout、offset、内联函数），前者入库版本化，diff 即 API 变更信号，也可驱动增量重编译。
- 以 Protobuf 的 diffstat 为例：C++ 改动只碰 `.cc` 就保证 API 不变；Java 改动则无从判断。
- Rust 的 cargo-semver-checks 可检测破坏性变更，但需手动接入且不完整（研究称 17.2% 的 crate 存在 semver 违规）；头文件把反馈提前到编辑器与编译阶段。

**Takeaways**
- 深模块可用“头文件大小 vs 源文件大小”直观衡量，大头文件是代码坏味道。
- 头文件让 API 变更在 Git diff 中可见，便于 SemVer 与代码评审。
- 预编译库（.a / .so / .dll）天然需要无实现的接口文件；Java 的 jar、Rust 的 ABI 都缺这一环。
- Python 的 `.pyi`、Ruby 的 `.rbs`、Kotlin 的 `expect/actual` 都是部分实现，但没有完整性保证。
