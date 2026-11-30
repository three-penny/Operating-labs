# 操作系统课程实验代码

本仓库按课程实验分支保存源码：`lab1` 为独立可执行程序，`lab2` 为裸机执行环境，`lab3` 为批处理操作系统。实验三的源码位于当前分支，报告单独保存在本地 `交付文件` 目录。

## 实验三环境

- Linux 容器：openEuler 24.03 LTS SP4（Docker 镜像 `myopeneuler:oslab`）
- Rust：仓库固定的 `nightly-2026-05-08`
- 目标：`riscv64gc-unknown-none-elf`
- 模拟器：QEMU 11.0.0；内核由 OpenSBI v1.9 generic 固件启动
- Windows Docker Desktop 下，仓库挂载到容器 `/mnt`

## 构建和运行

在容器中执行：

```bash
source /root/.cargo/env
cd /mnt
make env
make build
make run
```

OpenSBI 固件应位于仓库根目录 `bootloader/opensbi.bin`。本地验证使用 OpenSBI v1.9；固件文件不纳入 Git。

## 自动验证

```bash
make verify
```

验证会构建四个用户应用并启动批处理内核，检查 ELF 入口 `0x80200000`、Hello World 输出、非法指令与非法存储异常处理、幂运算和斐波那契结果以及应用退出。成功时输出 `EXPERIMENT 3 CHECKS PASSED`。实测输出保存在 `lab3/logs/`。

## 清理

提交代码前执行：

```bash
make clean
```

该命令清理 `user/target`、`os/target` 和生成的内核镜像/应用表，保留源代码、日志、截图和 Git 历史。清理后运行前重新执行 `make build`。

## 依赖适配

课程材料指定从 GitHub 获取 `riscv` crate，但本次 Docker 容器无法连接 GitHub。代码改用清华 TUNA 可访问的 crates.io 发布版 `riscv 0.11.1`，启用 `s-mode`；其 `sstatus` 封装没有可修改快照的方法，因此初始 U 态上下文通过 `csrr` 读取状态并清除 SPP 位。运行结果与课程目标一致。

用户应用链接到 `0x80400000`，供内核加载后在 U 态运行。`qemu-riscv64` 独立运行会遇到固定地址映射限制；本实验的最终行为由 `qemu-system-riscv64` 加载 OpenSBI 和内核验证。

## Git 记录和交付

每个实验步骤对应带学号和姓名的提交说明。当前 `lab3` 为本地实验分支，提交历史保留完整作者、时间和说明。课程平台交付代码时，保留完整 `.git/` 和本地 reflog；报告文件不放入 GitHub 代码分支。
