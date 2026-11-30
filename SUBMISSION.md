# 实验三源码提交说明

学号：24301048
姓名：余欣泽
代码分支：`lab3`（本地）
基线：实验二 `lab2` 分支提交 `5e09079`
远程仓库：https://github.com/three-penny/Operating-System.git

## 实验三实现与验证

在配置好的 openEuler 容器中执行 `make clean`、`make build` 和 `make verify`。内核入口为 `0x80200000`；四个用户程序依次加载到 `0x80400000` 的应用运行区。验证观察到 hello 应用的 U 态 `sret` 非法指令、非法存储应用的地址 0 页故障均被 Trap 处理并继续运行；幂运算和自定义斐波那契应用均通过 exit 系统调用正常结束。验证日志位于 `lab3/logs/step6-user-mode.log`。

- 用户库和应用：`user/src/`。
- 内核入口、加载器、系统调用和 Trap：`os/src/`。
- 应用嵌入生成脚本：`os/build.rs`。
- 完整验证输出：`lab3/logs/step6-user-mode.log`。
- 清理不会删除 Cargo.lock、源码、日志、截图或 Git 历史。

## 完整 Git 信息

分支按实验步骤形成多次提交，不压缩为单次提交，不伪造作者或历史时间。提交说明包含学号 `24301048` 和姓名 `余欣泽`；提交历史保留完整作者、时间与说明。提交历史可查看完整哈希、作者邮箱、提交时间、说明及文件差异。

```bash
git log --graph --oneline --decorate --all
git log --format=fuller --stat
git show <commit-hash>
git remote -v
git status --short --branch
```

课程平台代码包需包含隐藏目录 `.git/` 和本地 reflog。Reflog 不会由 GitHub push/clone 同步；请从包含本地分支的工作仓库制作交付包，不能只使用 GitHub Download ZIP 或 `git archive`。

## 复现和再次清理

在已安装固定 Rust 工具链与 QEMU 的 Linux 环境中：

```bash
source /root/.cargo/env
cd /mnt
make build
make run
make verify
make clean
```

本实验内核通过 `qemu-system-riscv64` 和 OpenSBI 运行。Windows 主机可使用 Docker Desktop；其他电脑需先按实验0报告配置环境，并将仓库挂载到容器 `/mnt`。清理后的代码包不携带预编译程序，运行前需要重新构建。实验报告另存本地并与代码包一起上传课程平台，不提交到 GitHub 代码分支。
