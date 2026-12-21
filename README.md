# 让 rCore 运行未经修改的 Linux 程序

rCore-Tutorial-v3 的 Linux ABI 兼容层。

rCore 是一个用 Rust 写的 RISC-V 教学内核，已经有进程、虚拟内存、文件系统和 59 个用户程序。这些用户程序按 rCore 自己的约定编译：系统调用号、参数传递、程序装载和启动参数布局都和 Linux 不同。这个项目在内核里加了一层 Linux 兼容，让同一个内核同时支持两套约定：原有程序不用迁移，Linux 静态程序不用修改二进制就能运行。

我们想验证的问题很具体：一个已经能运行自己用户程序的内核，能不能在不迁移原有程序、不修改 Linux 二进制的前提下，直接运行 Linux 程序。之所以值得做，是因为自己做的系统（课程、嵌入式、专用设备）常常能跑起来，却用不上现成的 Linux 软件，而通用软件都是按主流系统的接口写的。

成员：吕思睿、李劲翔

## 现在能跑到什么程度

| 程序 | 验证内容 | 结果 |
| --- | --- | --- |
| `min_raw` | 1920 字节，只用 `write(64)` 和 `exit(93)` | 打印 `[P1] hello from a Linux-ABI RISC-V binary` 后正常退出 |
| `min_std` | 6.9 MB，Rust 标准库 + musl | 打印 `[B] argv = ["min_std", "hello", "world"]` |
| `min_eno` | 故意调用未实现的 9999 号调用 | 进程收到 `-ENOSYS`，内核继续运行 |
| `min_file` | `openat`、`write`、`lseek`、`read`、`fstat`、`getdents64` | 输出 `min_file: openat/write/lseek/read/fstat/getdents64 passed` |
| `min_proc` | `clone`、`execve`、`wait4` | 输出 `min_proc: clone/execve/wait4 passed` |
| `busybox` | Alpine busybox-static 1.38.0-r9，RISC-V static-pie | `echo`、`cat /filex`、`ls /` 正常；`ls /` 的 66 项与主机同版本 busybox 逐行一致 |
| 原有用户程序 | 59 个用户程序和 `usertests` | `user/` 没有改动，`usertests` 输出 `Usertests passed!` |
| 性能 | 500,000 次 `getpid`，用 `get_time` 取前后毫秒 | 基线中位数 3792 ms，当前 3782 ms（各 3 次，差异在 QEMU 波动范围内） |

内核改动集中在 12 个文件，新增 1039 行、删除 76 行（`git diff c91bd375..afd0db7a -- os easy-fs`）；`user/` 目录下的原有用户程序没有任何改动。

实际终端输出（完整日志见 [验证报告](project/docs/verification.md)）：

```text
>> min_raw
[P1] hello from a Linux-ABI RISC-V binary
>> min_std hello world
[B] hello from std + musl
[B] argv = ["min_std", "hello", "world"]
>> min_eno
min_eno: calling unimplemented syscall 9999
min_eno: got -ENOSYS, kernel still alive
>> min_file
min_file: openat/write/lseek/read/fstat/getdents64 passed
>> min_proc
min_proc: clone/execve/wait4 passed
>> busybox echo hello
hello
>> busybox cat /filex
hello
```

## 问题出在三个地方

我们先用一个最小的 Linux 程序走了一遍。它 1920 字节，只有 10 条指令，先调用 `write` 打印一行，再调用 `exit` 退出。程序能被装入，也能进入用户态，但马上触发 `Illegal Instruction`。沿着这条线查下去，一共遇到三层问题。

### 装载：段不一定从页边界开始

Linux 只要求 ELF 段的文件偏移和内存地址“除以 4096 的余数相同”，并不要求段从页首开始。`min_raw` 的执行段从 `0x11200` 开始，页内偏移是 `0x200`；rCore 原来的装载器假设段从页边界开始，把内容写到了页首，整段代码向前错了 512 字节，CPU 在入口处读到空白。改成按页内偏移写入后，`min_raw` 第一次正常退出。

### 启动：标准库从用户栈顶找参数

标准库启动时要知道程序名、命令行参数和环境变量。Linux 把它们按固定格式放在用户栈顶，musl 的启动代码一上来就把栈顶的整数当作 `argc`。rCore 原来不往栈上放这个整数，而是用寄存器传 `argc` 和 `argv`。我们按 Linux 的布局构造了 `argc`、`argv`、`envp` 和 `auxv`，启动栈对齐到 16 字节，之后 6.9 MB 的 `min_std` 才能正常进入 `main` 并打印出参数。

### 系统调用：两套约定和 4/24

我们统计的 `min_std` 启动路径用到了 24 种系统调用，rCore 原来只有 4 种能直接对上。除了缺失，还有编号冲突：Linux 的 `dup` 是 23，rCore 放在 24；Linux 的 56 号是 `openat(dirfd, path, flags, mode)`，rCore 的 56 号是两参数的 `open`。更严重的是，内核遇到不认识的调用会直接 `panic`，整个系统一起崩掉。我们把系统调用入口扩展到 6 个参数（`a0` 到 `a5`），为每个进程记录它使用哪套 ABI，未实现的调用只返回 `-ENOSYS`。

## 实现上有几个关键选择

**ABI 是进程的属性。** `ProcessControlBlock` 里有一个 `abi` 字段，系统调用入口根据它把调用分给 rCore 或 Linux 的实现。这样两套约定可以在同一个内核里共存，不需要把原有的 59 个程序迁移到 Linux 约定。Linux 程序由 `execve` 启动时强制使用 Linux ABI；rCore 的 `exec` 则读取文件系统里的 `.linux-abi` 清单，清单由打包脚本生成，二进制本身不改。它相当于一个最小的 binfmt 注册。

```rust
pub fn syscall(syscall_id: usize, args: [usize; 6]) -> isize {
    let abi = current_process().inner_exclusive_access().abi;
    match abi {
        Abi::RCore => syscall_rcore(syscall_id, args),
        Abi::Linux => syscall_linux(syscall_id, args),
    }
}
```

**装载器处理页内偏移和 static-pie。** 按 `p_vaddr % 4096` 把段内容写进对应页，并把 ELF 头、入口和 `AT_PHDR` 的地址算对。Alpine 的 busybox 是 `ET_DYN` 的 static-pie，虚拟地址以 0 为基准；装载器给它加上 `0x10000` 的 load bias，程序自己的启动代码负责相对重定位，内核不需要实现动态链接器。

**文件、进程和内存能力按需补齐。** easy-fs 原来只能查找、创建、列目录和读写，没有文件大小、类型和目录项信息。我们补了 `size`、`is_dir`、`readdir`，在 `File` trait 上加了 `seek`、`metadata`、`readdir`，Linux 侧才实现了 `openat`、`lseek`、`fstat`、`newfstatat`、`getdents64`、`writev`。进程侧补了 fork 类型的 `clone`、`execve`、`wait4`、`exit_group`，内存侧补了 `brk` 和匿名 `mmap`。

兼容层现在有 37 个 Linux 调用号进入分派表：25 个有实际处理，10 个是返回成功的最小桩，2 个（`sysinfo`、`mremap`）明确返回 `-ENOSYS`。每一项的实现程度、为什么当前验收够用、以及还没做的部分，写在 [设计说明](project/docs/design.md) 里。

## 复现

在仓库根目录执行：

```bash
rustup target add riscv64gc-unknown-linux-musl   # 一次性
project/scripts/build-programs.sh                # 编译 5 个 Linux 测试程序
project/scripts/pack-fs-img.sh                   # 构建内核、注入测试程序、生成文件系统镜像
project/scripts/run-qemu.sh                      # 启动 QEMU；退出按 Ctrl-A 再按 X
```

进入 rCore 命令行后执行：

```text
min_raw
min_std hello world
min_file
min_proc
usertests
busybox ls /
```

busybox 二进制不随仓库提交，获取方式见 [project/third_party/README.md](project/third_party/README.md)。没有放 busybox 时，其余 5 个测试程序仍会被注入。

验证环境是 WSL2 / Ubuntu 24.04 x86_64、rustc 1.98.x、QEMU 8.2.2。测试方法、基准数据、原始日志索引和未覆盖项见 [验证报告](project/docs/verification.md)。

## 当前边界

- 只支持静态链接的 RISC-V Linux 程序。内核没有动态加载器，glibc 版 busybox 不在验收范围内。
- 没有进程级当前工作目录：相对路径目前按根目录解析，验收用的是 `/filex` 和 `ls /`。
- 没有 `mkdir`、`rmdir`、`unlink`、`rename` 等目录操作，easy-fs 本身也不支持。
- 没有 Linux 线程：`clone` 只支持 fork 类调用，带 `CLONE_VM` 或 `CLONE_THREAD` 时返回 `-ENOSYS`。信号只做了启动所需的最小返回，`tkill`、`sigaltstack`、`rt_sigaction` 等是空实现。
- 文件映射 `mmap`、`MAP_FIXED`、`mprotect`、`munmap` 的完整语义没有实现；`brk` 只增不减；`sysinfo`、`mremap` 返回 `-ENOSYS`。
- ABI 由 `.linux-abi` 清单显式选择，不是从 ELF 文件自动识别；错误码转换也还比较粗。
- 只在 QEMU 的 rCore-Tutorial 环境做过验证，没有在 K210 开发板上跑过。

## 文档和代码入口

文档：

| 文件 | 内容 |
| --- | --- |
| [project/docs/design.md](project/docs/design.md) | 总体结构、装载与启动栈、系统调用层、设计取舍、代码导读 |
| [project/docs/verification.md](project/docs/verification.md) | 测试矩阵、原始日志索引、回归与基准方法、复现步骤 |
| [project/docs/proposal.md](project/docs/proposal.md) | 立项目标和最终完成情况对照 |
| [project/docs/feasibility.md](project/docs/feasibility.md) | 2026-10 立项前的可行性验证记录（历史文档） |
| [project/evidence/](project/evidence/) | 全部原始运行日志 |
| [project/programs/](project/programs/) | 5 个 Linux 测试程序源码 |
| [project/scripts/](project/scripts/) | 交叉编译、镜像注入、启动脚本 |
| [project/bench/](project/bench/) | 系统调用开销基准的源码和复现步骤 |
| [project/docs/upstream-rCore-Tutorial-v3.md](project/docs/upstream-rCore-Tutorial-v3.md) | 上游仓库 README 的存档 |

主要内核改动：

- [`os/src/mm/memory_set.rs`](os/src/mm/memory_set.rs)：ELF 装载、页内偏移、`ET_DYN` load bias、`ElfInfo`
- [`os/src/task/process.rs`](os/src/task/process.rs)：`Abi` 字段、Linux 启动栈、进程 `exec`/`fork`
- [`os/src/trap/mod.rs`](os/src/trap/mod.rs) 和 [`os/src/syscall/mod.rs`](os/src/syscall/mod.rs)：系统调用入口和 ABI 分派
- [`os/src/syscall/linux.rs`](os/src/syscall/linux.rs)：Linux 系统调用实现
- [`os/src/syscall/process.rs`](os/src/syscall/process.rs)：`.linux-abi` 清单判断和 `execve`
- [`os/src/fs/inode.rs`](os/src/fs/inode.rs)、[`os/src/fs/mod.rs`](os/src/fs/mod.rs)、[`easy-fs/src/vfs.rs`](easy-fs/src/vfs.rs)：文件元数据、定位、目录项

## 团队与上游

- 吕思睿：内核装载与启动路径、系统调用分派框架。
- 李劲翔：系统调用兼容层实现、交叉编译与验证脚本。
- 共同：联调、回归测试和文档。

项目基于 [rCore-Tutorial-v3](https://github.com/rcore-os/rCore-Tutorial-v3)，基线是分支 `oslab-2026-base` 的 commit `c91bd3752b53ff48555aef4e3c7b8d5ddc8ee6e1`。上游 README 原文保存在 [project/docs/upstream-rCore-Tutorial-v3.md](project/docs/upstream-rCore-Tutorial-v3.md)。许可证见 [LICENSE](LICENSE)。
