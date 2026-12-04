# 实验四 多道程序与协作式调度

学号 **24301048**，姓名 **余欣泽**。代码位于 `lab4` 分支，基于实验三 `lab3` 的 `ac2b6eb`。

内核将 A、B、C 三个用户程序同时装入不同物理地址。每个程序输出一行后调用 `yield_()`，内核轮转到下一个 Ready 任务。三个程序各输出五行并正常退出，最后通过 SBI 关机。

## 环境与复现

- openEuler 24.03 LTS SP4；本机 Docker 镜像 `myopeneuler:oslab`，容器 `gardeneros-lab4`，源码挂载到 `/mnt`。
- Rust `nightly-2026-05-08`，目标 `riscv64gc-unknown-none-elf`，cargo-binutils、llvm-tools、Python 3、GNU Make。
- QEMU 11.0.0，单 hart；OpenSBI v1.9 generic 固件沿用实验三，存放于 `bootloader/opensbi.bin`，不纳入 Git。
- 固件项目来源：<https://github.com/riscv-software-src/opensbi/releases/tag/v1.9>。直接 clone 不包含本机 Docker 镜像和固件，需先准备实验零环境及兼容的 RISC-V virt 固件。

Windows 已有本机容器时先执行 `docker start gardeneros-lab4`，再执行 `docker exec -it gardeneros-lab4 bash`。在 Linux 环境中：

```bash
source /root/.cargo/env
cd /mnt
make clean
make build
make run
make verify
make verify-edge
make clean
```

`make verify` 检查内核入口、三个应用入口及 ELF 段边界、完整 ABC 轮转顺序、成功标志、退出次数、中文身份输出与正常关机。成功输出 `EXPERIMENT 4 CHECKS PASSED`。

`make verify-edge` 在临时副本内验证单任务 yield、四任务不同退出时机、s0–s11 寄存器/栈/BSS 保持、非法指令任务退出后继续运行，以及拒绝零应用、超过四个应用和超大 BSS。成功输出 `EXPERIMENT 4 EDGE CHECKS PASSED`。

## 实现位置

| 部分 | 文件 | 作用 |
| --- | --- | --- |
| 应用链接 | `user/build.py`、`user/src/linker.ld` | 按文件名排序，生成独立链接脚本，检查 128 KiB 槽位上限 |
| 用户调用 | `user/src/syscall.rs`、`user/src/lib.rs` | 封装编号 124 的 yield 系统调用 |
| 示例应用 | `user/src/bin/` | 输出 A/B/C，每行后主动让出 CPU |
| 加载 | `os/src/config.rs`、`os/src/loader.rs` | 一次加载全部应用，分配各自的双栈，复制后执行 fence.i |
| 任务 | `os/src/task/` | 保存 ra、s0–s11 和栈指针，管理四种状态，循环选择 Ready 任务 |
| Trap 和调用 | `os/src/trap/`、`os/src/syscall/` | ecall 分发、异常退出、yield/exit 调度、当前应用缓冲区检查 |
| 启动 | `os/src/main.rs` | 初始化、加载应用、启动首任务，显示学号姓名 |

内核入口为 `0x80200000`；应用入口为 `0x80400000`、`0x80420000`、`0x80440000`。每个任务拥有 8 KiB 用户栈和 8 KiB 内核栈。

## 相对实验指导的适配

保留指导中的基地址、步长、任务状态和 13 个寄存器的上下文布局。生成链接脚本到 `user/target/linkers/`，避免修改源模板；采用当前 Rust 工具链所需的 `unsafe(no_mangle)` 和 `unsafe extern` 语法。可写栈使用 `UnsafeCell`；上下文保存使用可写指针；切换前释放任务管理器借用。所有任务结束后正常 SBI 关机，替代指导中的 panic。异常处理终止当前任务并继续调度，避免返回同一故障指令。

本实验只实现单核协作式调度，不支持定时器抢占。应用若不主动让出 CPU，其他应用就无法运行。不同物理区域不等同于页表地址空间隔离；本实验没有完整进程资源管理，也不保存浮点/向量状态，测试应用只使用整数。

## 提交与检查

```bash
git status --short --branch
git log --oneline lab3..lab4
git reflog show refs/heads/lab4 --date=iso
```

每一步提交说明包含学号、姓名和步骤编号。reflog 属于本地记录，不会随 GitHub 推送同步。当前目录为 Git worktree，`.git` 是指向主仓库的文件，须保留 `C:/Users/yxzdt/GardenerOS/.git`。报告和本次截图、日志保存在本地，不上传 GitHub。旧的 `lab1/`、`lab2/`、`lab3/` 目录为继承的历史资料。
