# project 目录

项目总览、运行结果和使用方式见仓库根的 [README.md](../README.md)。这里放兼容层的测试程序、构建脚本、原始证据和技术文档。

## 目录

| 路径 | 内容 |
| --- | --- |
| [`docs/design.md`](docs/design.md) | 设计说明：进程级 ABI、装载、启动栈、系统调用、文件/进程/内存改动、取舍和边界 |
| [`docs/verification.md`](docs/verification.md) | 验证报告：测试矩阵、环境、回归、基准、复现步骤和日志索引 |
| [`docs/proposal.md`](docs/proposal.md) | 立项目标和最终完成情况对照 |
| [`docs/feasibility.md`](docs/feasibility.md) | 2026-10 立项前的可行性验证记录（历史文档） |
| [`docs/upstream-rCore-Tutorial-v3.md`](docs/upstream-rCore-Tutorial-v3.md) | 上游 rCore-Tutorial-v3 的 README 原文 |
| [`programs/`](programs/) | 5 个 Linux 测试程序源码：`min_raw`、`min_std`、`min_eno`、`min_file`、`min_proc` |
| [`scripts/`](scripts/) | 交叉编译、镜像注入、启动 QEMU 的脚本 |
| [`bench/`](bench/) | 系统调用开销基准的源码和复现步骤 |
| [`third_party/`](third_party/) | busybox 的获取说明，二进制不入库 |
| `evidence/` | 原始运行日志和对照输出 |
| `build/` | 编译产物，由脚本生成，不入库 |

内核改动不在本目录：ELF 装载、Linux 启动栈、系统调用分派和兼容层实现直接在 `os/`、`easy-fs/` 中，由 Git 跟踪。

## 快速开始

在仓库根目录执行：

```bash
rustup target add riscv64gc-unknown-linux-musl   # 一次性
project/scripts/build-programs.sh
project/scripts/pack-fs-img.sh
project/scripts/run-qemu.sh                      # 退出按 Ctrl-A 再按 X
```

进入 rCore 命令行后执行 `min_raw`、`min_std hello world`、`min_file`、`min_proc` 或 `usertests`。

busybox 的获取方式见 [`third_party/README.md`](third_party/README.md)；取到后放到 `third_party/bin/busybox`，`pack-fs-img.sh` 会自动注入。
