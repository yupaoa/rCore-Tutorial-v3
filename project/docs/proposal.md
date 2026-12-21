# 立项提案与完成情况

## 1. 项目信息

- 项目名称：为 rCore 增加 Linux 系统调用兼容层
- 项目类型：工程型
- 成员：吕思睿（10242140407）、李劲翔（10255102402）
- 分工：
  - 吕思睿：内核装载与启动路径、系统调用分派框架；
  - 李劲翔：系统调用兼容层、交叉编译与验证脚本；
  - 共同：联调、回归测试和文档。
- rCore 基线：`rCore-Tutorial-v3` 分支 `oslab-2026-base`，commit `c91bd3752b53ff48555aef4e3c7b8d5ddc8ee6e1`。
- 完成时间：2026-12-14。最终实现见 [design.md](design.md)，验证结果见 [verification.md](verification.md)。
- 立项前排查：用一个 1920 字节的最小 Linux 程序复现了装载、启动和系统调用三处障碍，记录见 [feasibility.md](feasibility.md)。

## 2. 立项目标和完成情况

| 目标 | 立项时的目标 | 完成情况 |
| --- | --- | --- |
| G1 | 让内核正确装入 Linux 程序，并按 Linux 规则准备启动参数；最小程序打印一行字并正常结束 | 装载器按 ELF 段的页内偏移写入；启动栈按 Linux 布局构造。`min_raw` 打印 `[P1] hello from a Linux-ABI RISC-V binary` 后退出，见 `evidence/2026-12-03-minraw-ok.log` |
| G2 | 搭好兼容层框架：6 参数入口、调用识别和分流、未支持调用的安全处理；原有程序行为不变 | 进程 PCB 增加 ABI 标记；`min_eno` 收到 `-ENOSYS` 后内核继续运行；`usertests` 通过，原有 59 个用户程序未改 |
| G3 | 补齐普通程序所需的文件、内存、进程调用；标准库静态程序能打印、读参数、读写文件 | `min_std` 打印参数；`min_file` 完成创建、写入、定位、读回、`fstat` 和目录枚举；`min_proc` 完成 `clone`/`execve`/`wait4` |
| G4 | 运行真实的 Linux 工具集，至少 3 个 busybox 命令 | Alpine busybox 1.38.0-r9 的 `echo`、`cat /filex`、`ls /` 正常；`ls /` 的 66 项目录项与主机同版本 busybox 逐行一致 |

## 3. 做法

方案分三层：

1. **装载**：按 `p_vaddr % 4096` 把 ELF 段写到页内正确位置；对 `ET_DYN` 的 static-pie 使用 `0x10000` 的 load bias，并把 `AT_PHDR`、入口和段地址一起加上这个偏移。
2. **启动**：按 Linux 约定在用户栈顶放 `argc`、`argv`、`envp` 和 `auxv`，`sp` 保持 16 字节对齐；原有 rCore 程序的启动栈保持不动。
3. **系统调用**：系统调用入口从 3 个参数扩展到 6 个；每个进程记录自己的 ABI，入口按 ABI 分派；未实现的调用返回 `-ENOSYS`，不再 `panic`。

兼容层不是只翻译调用号。文件系统补了文件大小、类型和目录项查询，内核侧补了 `openat`、`lseek`、`fstat`、`getdents64`、`writev`，以及 fork 类 `clone`、`execve`、`wait4`、`brk` 和匿名 `mmap`。详细的数据结构、代码路径和设计取舍见 [design.md](design.md)。

## 4. 指标对照

| 指标 | 立项时的基线/目标 | 最终结果 |
| --- | --- | --- |
| 系统调用可用率 | 4 / 24 → 24 / 24（基准是最小静态程序用到的 24 种调用，不是 Linux 全集） | 24 个基准调用号都进入了分派表，`min_std` 可以启动和退出；但按“每个调用完整实现”的严格口径，这一项没有全部达到：`sysinfo`、`mremap` 仍返回 `-ENOSYS`，`tkill`、`sigaltstack`、`rt_sigaction`、`munmap`、`mprotect` 是为启动路径提供的最小空实现 |
| 可直接运行的 Linux 程序数 | 必须 ≥ 2：`min_raw`、`min_std`；争取 ≥ 5：另加 busybox 的 3 个命令 | 5 个自写 Linux 程序全部通过；busybox 的 `echo`、`cat /filex`、`ls /` 三个命令通过 |
| 未实现调用的后果 | 内核崩溃 → 进程收到 `-ENOSYS`，内核继续运行 | 已做到；`min_eno` 和 `usertests` 日志可以复现 |
| 内核改动规模 | 预计 600–1000 行、6–8 个文件（估算，不作为验收项） | 12 个文件、+1039/−76 行（`git diff c91bd375..afd0db7a -- os easy-fs`）；多出的文件主要是 easy-fs 和 `os/src/fs` 的接口改动，`user/` 未改动 |
| 系统调用分派开销 | 系统调用密集用例耗时增幅 < 5% | 500,000 次 `getpid` 的中位数从 3792 ms 到 3782 ms（各 3 次），在 QEMU 波动范围内；没有观察到系统性变慢，但也不能据此声称提速 |

## 5. 验证和交付

- 五个自写程序：`min_raw`、`min_std`、`min_eno`、`min_file`、`min_proc`。
- 真实程序：busybox 的 `echo`、`cat /filex`、`ls /`；目录输出与主机逐行比较。
- 回归：原有 59 个用户程序源码未改，`usertests` 输出 `Usertests passed!`。
- 性能：500,000 次 `getpid` 基准，保存了基线和当前版本各 3 次原始结果。
- 交付：代码在 `os/`、`easy-fs/`；测试程序、脚本和日志在 `project/`；技术文档在 `project/docs/`。

测试环境、完整输出、复现命令和原始日志索引见 [verification.md](verification.md)。

## 6. 与原计划的偏差

- 没有实现进程级当前工作目录；相对路径按根目录解析，验收使用绝对路径。
- 不支持动态链接和 glibc 版 busybox；只做静态程序，busybox 使用 Alpine 的 musl static-pie 版本。
- 没有 Linux 线程和真实的信号处理；`clone` 只支持 fork 类调用，信号调用只提供启动所需的最小返回。
- `mmap` 只支持匿名映射；`munmap`、`mprotect` 不改变页表；`brk` 只增不减。
- ABI 由打包脚本生成的 `.linux-abi` 清单选择，不是从 ELF 自动识别。
- 只在 QEMU 上验证，没有测试 K210 开发板。

这些偏差的原因是 rCore 现有文件系统和内存模型的限制，以及把验收范围固定在“能运行未经修改的静态程序和 busybox 的 3 个命令”上。更完整的逐项说明见 [design.md](design.md) 第 8 节。
