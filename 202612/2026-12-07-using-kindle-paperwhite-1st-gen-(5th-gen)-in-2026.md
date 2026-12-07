# Using Kindle Paperwhite 1st gen (5th gen) in 2026
- URL: https://issei.space/blog/kindle-paperwhite-5th-gen-2026/
- Added: 2026-12-07 01:26:20

## TL;DR
作者 20 美元购入二手初代 Kindle Paperwhite，记录越狱、安装 KOReader/KUAL/kterm 的过程与体验，认为只读书不必越狱，但折腾后仍值得。

## Summary
作者在 2026 年花 20 美元购入二手初代 Kindle Paperwhite（第 5 代），想以低成本尝试电子墨水阅读，缓解手机阅读带来的眼疲劳。文章记录了设备规格、越狱路线、安装 KUAL/KOReader/kterm 的步骤，以及实际使用体验与界面改进方法。核心结论是：只读书不必越狱；越狱后这台老设备仍可作 Linux 小终端和可定制阅读器，值得折腾但有限制。

**逻辑脉络**
- 先交代购买动机与选型：预算低、买二手、看重可折腾性。
- 再回答是否必须越狱：原生系统可读书，越狱主要为运行自制软件。
- 详细给出“降级到 5.4.4→越狱→升级到 5.6.1.1→打 hotfix”的链路。
- 然后说明 KUAL、KOReader、kterm 的用途与手动安装的目录结构。
- 最后评估阅读体验、UI 改进、注意事项和后续用途。

**Takeaways**
- 只阅读不必越狱：用 Calibre 转 azw3 即可；越狱主要为自定义软件。
- 越狱需按顺序降级、越狱、升级、hotfix，且不要恢复出厂，否则可能无法重新注册。
- KUAL 是启动器，KOReader 负责多格式阅读，kterm 提供 root 终端；应用须放在 extensions 目录下。
- 用“Start KOReader（no framework）”可避免唤醒闪屏，SimpleUI 能简化界面；退出 KOReader 后才能 USB 传书。
- 老设备有电池、外壳和接口老化风险，但 20 美元满足阅读与折腾需求；后续可做 RSS、仪表盘或智能家居终端。
