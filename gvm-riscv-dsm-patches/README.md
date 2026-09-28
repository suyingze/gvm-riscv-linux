# GVM RISC-V DSM Linux 补丁归档

本目录保存 RISC-V GVM DSM 内核侧补丁。源码的权威版本是本仓库的
`riscv-dsm` 分支；补丁主要用于离线归档、代码审阅和从指定基线重建。

## 版本关系

- 仓库：`git@github.com:suyingze/gvm-riscv-linux.git`
- shared-memory 基线：`372b245b5d36`（`riscv-shared-memory` 快照）
- round12 DSM 快照：`0b8855a5c192`
- 双机 round13 源码提交：`14a530dc386a`
- round13 源码 tree：`6501055ad38b774c0703c908d0c6ab0ac7633d50`

推荐直接检出完整分支：

```bash
git switch riscv-dsm
```

## 补丁顺序

| 顺序 | 文件 | 作用 |
| --- | --- | --- |
| 1 | `0001-kvm-riscv-add-minimal-tcp-ivy-dsm.patch` | 在 shared-memory 基线上加入 TCP/Ivy DSM、页状态管理和 RISC-V DSM KVM 接口 |
| 2 | `0002-kvm-riscv-disable-sbi-sta-for-dsm.patch` | DSM VM 中禁用绕过 Ivy 页所有权协议的 SBI STA 宿主写入 |
| 3 | `0003-KVM-RISC-V-synchronize-remote-HSM-startup.patch` | 双机 HSM 启动前同步 secondary boot page，并以源节点 Guest counter 样本重建目标节点时钟偏移 |

三份补丁都是必需补丁，必须按顺序应用。补丁目录需要先复制到源码树外，
因为切换到 shared-memory 基线后该目录不存在。例如：

```bash
PATCH_DIR=/absolute/path/to/gvm-riscv-dsm-patches
git checkout 372b245b5d36
git apply "$PATCH_DIR/0001-kvm-riscv-add-minimal-tcp-ivy-dsm.patch"
git apply "$PATCH_DIR/0002-kvm-riscv-disable-sbi-sta-for-dsm.patch"
git apply "$PATCH_DIR/0003-KVM-RISC-V-synchronize-remote-HSM-startup.patch"
```

上述补丁链已在临时 worktree 中实际应用；重建后的 tree 与
`14a530dc386a` 完全一致。

## round13 的关键变化

- HSM 路由 ABI 增加源 `dsm_id` 和源节点的 Guest cycle 样本。
- 远端 vCPU 启动前，将 opaque 指向的启动页设为无效并从源 owner 获取最新页。
- 每个 VM 只进行一次跨宿主 Guest timer 重基准，避免物理计数器起点不同或网络抖动导致 Guest 时间倒退。
- `dsm_debug` KVM 模块参数可开启详细 DSM/Ivy 事务日志。

`include/uapi/linux/kvm.h` 中的 `struct kvm_dsm_riscv_hsm` 与 QEMU
`linux-headers/linux/kvm.h` 必须保持完全一致，因此 Linux `0003` 必须与
QEMU 补丁归档中的 `0004` 配套使用。

## 已验证范围

2026-09-28 的归档版本已经完成两台物理 RISC-V 主机的 TCP 直连启动验证：

- node0 承载 Guest CPU0-1，node1 承载 Guest CPU2-3；
- 同一个 Linux Guest 完成内核启动、四核上线、systemd 初始化和登录；
- 两台服务器部署的 `kvm.ko` 与 QEMU 可执行文件逐字节一致；
- 完成 CPU 压力和 OpenSSL SHA-256 应用负载的短时运行验证。

这是研究原型归档，不代表长时间稳定性或生产可用性结论。
