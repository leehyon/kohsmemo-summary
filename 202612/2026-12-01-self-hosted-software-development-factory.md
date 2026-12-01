# Self-hosted software development factory
- URL: https://kudmitry.com/articles/self-hosted-software-development-factory/
- Added: 2026-12-01 05:36:38

## TL;DR
作者用 Proxmox 搭家庭自托管开发工厂：每项目一 VM，Forgejo 管 issue/CI，tipoca 调度 Claude Code，VLAN 与 agent-vault 隔离，人工审查。

## Summary
作者把本地 AI 编码负载迁到家中常开的 Dell Optiplex 微型主机，用 Proxmox 运行“每项目一 VM”的开发工厂，并通过 VPN 远程接入。核心目标是隔离、可重建、全自托管与尽量自动化，让人只在 Forgejo issue/PR 层审查，必要时再进入 tmux 接管。

**逻辑脉络**
- 硬件与虚拟化：Proxmox + 另一台 Tiny 主机，Pulse 监控。
- 网络：服务 VLAN `srv` 与开发 VLAN `dev` 分离，仅开必要 ACL；DHCP 广播不能跨 VLAN，用 LXC 中的 dnsmasq 中继。
- 服务：Technitium 做 DNS/DHCP 与 Magic DNS；Forgejo 做 Git/CI，runner 放独立 VLAN；部署移到 Semaphore，避免 CI 持有生产密钥；agent-vault 代理 API key，VM 不持有秘密。
- 供给：cloud-init 模板 + Ansible + `kamino` CLI，创建 VM、Forgejo bot、vault、dotfiles。
- 工作流：`tipoca` 监听 Forgejo webhook，按 issue 标签启动 Claude Code tmux 会话；周期任务写 `.agents/jobs/*.md`，用 systemd timer 与 safe-outputs 限制权限；失败 Pushover 通知。

**底层逻辑**
- 不可信 agent 默认隔离：VM 可丢弃，网络最小权限，秘密不进 VM。
- 复用现有工具而非造控制面板：Forgejo 作交互面，tmux 作观察/接管面。
- 知识随项目走：`AGENTS.md`/`docs/` 持久化，避免 VM 重建丢失。

**Takeaways**
- 用“issue 标签 + webhook + tmux + Claude Code”把代理变成可审查的远程开发流水线。
- 安全边界靠 VLAN、独立 runner、Semaphore 与 agent-vault 分层实现。
- 周期任务必须降权，并通过 `tipoca` 的 safe-outputs 代为写回。
- 全自动仍保留人工 review 与随时接管，适合重活而非替代本地开发。
