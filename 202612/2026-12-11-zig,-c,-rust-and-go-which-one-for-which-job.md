# Zig, C, Rust and Go: Which One for Which Job
- URL: https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/
- Added: 2026-12-11 01:43:45

## TL;DR
作者按项目语言、目标编译器、安全边界与维护周期选型：C 贴旧生态，Rust 防内存安全漏洞，Go 做服务与 CLI，Zig 做小工具和底层控制；四者可混合使用。

## Summary
作者并非认为 Zig 适合一切，而是把 C、Rust、Go、Zig 放在项目约束、安全需求、维护周期与生态中比较，并给出自己的选型顺序。

**底层逻辑**
- 先看代码是否要进入既有项目；若是，沿用项目语言。
- C：目标平台只有 C 编译器、需要长期稳定，或补丁/模块必须贴 C 生态。
- Rust：处理不可信输入，内存 bug 会变成安全问题，需无 GC 的编译期内存安全。
- Go：网络服务、数据库与 API 程序、复杂 CLI 与长期多人维护；标准库、goroutine、cobra/viper 省事。
- Zig：小工具、精确控制内存、调用 C、理解系统调用；但未到 1.0，升级常破坏代码。

**Takeaways**
- 选型是约束驱动的决策树，不是语言排名。
- C 求兼容与贴近既有 C 工程，Rust 求安全保证，Go 求服务与开发效率，Zig 求底层控制与可读性。
- 四者可混合：Zig 可编译/调用 C，zig cc 也可跨编译 C。
- 作者日常多用 Zig 与 Go，但这反映其工具/服务型工作，而非语言绝对优劣。
