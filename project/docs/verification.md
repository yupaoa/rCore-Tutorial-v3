# 验证报告：rCore 上的 Linux 静态程序

> 代码与测试数据对应提交 `afd0db7a`（2026-12-14）。内核代码改动集中在 `c91bd375` 之后的 4 个 feat/fix 提交，本文档提交本身没有修改内核代码。设计说明见 [design.md](design.md)，立项前的排查见 [feasibility.md](feasibility.md)。

## 1. 环境

| 项目 | 版本 / 说明 |
| --- | --- |
| 宿主 | WSL2，Ubuntu 24.04，x86_64 |
| 内核编译 | rustc 1.98.x，target `riscv64gc-unknown-none-elf` |
| 模拟器 | QEMU 8.2.2，`qemu-system-riscv64`，使用仓库内的 RustSBI-QEMU |
| Linux 程序编译 | rustc target `riscv64gc-unknown-linux-musl`，链接器 `rust-lld`，静态链接 |
| rustc 链接参数 | `-C linker=rust-lld -C panic=abort -C opt-level=2`；最小程序加 `-C relocation-model=static -C link-arg=-static`，标准库程序用 `-C target-feature=+crt-static` |
| 文件系统镜像 | 仓库内的 `easy-fs-fuse`，由 `project/scripts/pack-fs-img.sh` 生成 |
| busybox | Alpine busybox-static 1.38.0-r9，riscv64 static-pie；主机对照为同版本 x86_64 |
| rCore 基线 | `rCore-Tutorial-v3` 分支 `oslab-2026-base`，commit `c91bd3752b53ff48555aef4e3c7b8d5ddc8ee6e1` |

编译 Linux 程序时遇到过一个环境问题：Rust 默认使用宿主机的 x86_64 链接器，链接 RISC-V 目标会失败，所以脚本显式使用 `rust-lld`；另外 `-nostartfiles` 是 gcc 的参数，不能传给 lld。这两个问题记录在 [feasibility.md](feasibility.md) 里。

## 2. 测试程序

五个 Linux 测试程序都在 [`project/programs/`](../programs)，源码和二进制分开：二进制由脚本生成，放在 `project/build/`，不提交。

| 程序 | 源码 | 覆盖内容 |
| --- | --- | --- |
| `min_raw` | `min_raw.rs` | 不使用标准库，只用 `write(64)`、`exit(93)`；验证装载、入口和最小系统调用 |
| `min_std` | `min_std.rs` | 使用 Rust 标准库和 musl，验证启动栈、参数和标准库初始化 |
| `min_eno` | `min_eno.rs` | 故意调用不存在的 9999 号调用，验证 `-ENOSYS` 只影响当前进程 |
| `min_file` | `min_file.rs` | `openat` 创建/读文件、`write`、`close`、`lseek`、`fstat`、`getdents64` |
| `min_proc` | `min_proc.rs` | `clone(SIGCHLD)`、子进程 `execve(/min_eno)`、父进程 `wait4` |

第三方的 busybox 用来验证真实程序：Alpine 的 `busybox-static` 是 static-pie（`ET_DYN`），不是普通的 `ET_EXEC`。二进制不提交，获取方式在 [project/third_party/README.md](../third_party/README.md)。

## 3. 结果

### 3.1 五个自写程序

`project/evidence/2026-12-03-minraw-ok.log` 中：

```text
>> min_raw
[P1] hello from a Linux-ABI RISC-V binary
```

`project/evidence/2026-12-13-m2-minstd-ok.log` 中：

```text
>> min_std hello world
[B] hello from std + musl
[B] argv = ["min_std", "hello", "world"]
```

`project/evidence/2026-12-13-m2-enosys.log` 中：

```text
>> min_eno
min_eno: calling unimplemented syscall 9999
min_eno: got -ENOSYS, kernel still alive
>> hello_world
Hello world from user mode program!
```

后面一行 `hello_world` 是原来的 rCore 程序，用来表明内核在未实现调用返回之后还能继续运行其他程序。

`project/evidence/2026-12-14-g3-minfile.log` 中：

```text
min_file: openat/write/lseek/read/fstat/getdents64 passed
```

`project/evidence/2026-12-14-g4-trace.log` 中：

```text
>> min_proc
[linux] nr=220 a0=0x11 a1=0x0 a2=0x0 ret=4
[linux] nr=221 ...
...
[linux] nr=260 a0=0x4 a1=0x113ea0 a2=0x0 ret=4
min_proc: clone/execve/wait4 passed
```

这里的 `[linux]` 行来自临时打开的系统调用轨迹开关（源码里的 `LINUX_SYSCALL_TRACE`，当前为 `false`），正常运行时不会打印。`min_proc` 的子进程执行 `min_eno`，所以日志中间能看到 `min_eno` 的 `-ENOSYS` 检查。

### 3.2 busybox

`project/evidence/2026-12-14-g4-clean.log`：

```text
>> busybox echo hello
hello
>> busybox cat /filex
hello
>> busybox ls /
adder
adder_atomic
...
```

`ls /` 在 rCore 和主机上的完整输出分别是 `2026-12-14-g4-ls-rCore.txt`、`2026-12-14-g4-ls-host.txt`，各有 66 行。直接比较：

```bash
diff project/evidence/2026-12-14-g4-ls-host.txt \
     project/evidence/2026-12-14-g4-ls-rCore.txt
```

没有输出，退出码为 0。主机使用的是同版本的 x86_64 busybox，所以比较的是同一工具本身的输出，而不是另外写的一份期望列表。

### 3.3 原有程序回归

`project/evidence/2026-12-14-g4-usertests.log` 最后是：

```text
34 of sueecssed apps, 9 of failed apps run correctly.
Usertests passed!
```

`usertests` 的上游设计就是 34 个应成功用例加 9 个应失败用例（例如 `stack_overflow`、`store_fault`、`priv_csr`、`adder` 等）；这里确认两组都按预期退出。这个日志里会出现各用例的 panic 或 `SIGABRT` 信息，那是失败用例的预期结果，不是内核出错。

源码层面，`git diff c91bd375..afd0db7a -- user/` 为空：原有 `user/src/bin` 下的 59 个 `.rs` 用户程序、汇编文件和链接方式都没有改动。

### 3.4 系统调用开销

基准程序是 [`project/bench/syscall_bench.rs`](../bench/syscall_bench.rs)：它连续调用 500,000 次 rCore 的 `getpid(172)`，用 `get_time(169)` 取前后毫秒数，打印 `BENCH_MS=`。两次内核的对比：

- 基线：commit `9c8ad8f4`，有装载修复，但系统调用入口还是 3 参数、没有 ABI 分派；
- 当前：commit `a96fb6d3` 的内核代码，6 参数入口、按进程 ABI 分派；
- 使用同一个文件系统镜像，QEMU 8.2.2，每次运行 3 遍。

| 运行 | 基线 (ms) | 当前 (ms) |
| --- | --- | --- |
| 1 | 3814 | 3698 |
| 2 | 3641 | 3879 |
| 3 | 3792 | 3782 |
| 中位数 | 3792 | 3782 |

两次中位数相差 10 ms（-0.26%），但单次结果的波动有约 200 ms，当前版本的第 2 次甚至高于基线的大多数运行。因此结论只能是“没有看到系统性变慢，满足小于 5% 的回归约束”，不能据此说性能提升了。原始数据在 `2026-12-14-g42-bench-{baseline,current,summary}.log`。

## 4. 改动规模

```bash
git diff --shortstat c91bd375..afd0db7a -- os easy-fs
```

结果是 12 个文件、1039 行新增、76 行删除。这是内核和设备侧代码，不包括 `project/` 下的测试程序、脚本、证据和文档；`user/` 没有改动。

## 5. 复现步骤

需要 Rust 工具链和 `qemu-system-riscv64`。`os/Makefile` 的 `env` 目标会在需要时检查 `rust-objcopy`/`rust-objdump`、`rust-src` 和 `llvm-tools-preview`；QEMU 需要能在 `PATH` 中找到。仓库里使用的 QEMU 版本是 8.2.2。

```bash
rustup target add riscv64gc-unknown-linux-musl   # 一次性

project/scripts/build-programs.sh                # 编译 min_raw/min_std/min_eno/min_file/min_proc
project/scripts/pack-fs-img.sh                   # 构建内核、拷贝用户程序、注入 Linux 程序和 .linux-abi 清单
project/scripts/run-qemu.sh                      # 启动 QEMU（Ctrl-A 后按 X 退出）
```

如果要看 busybox，先从 [project/third_party/README.md](../third_party/README.md) 获取 `busybox.static`，放到 `project/third_party/bin/busybox`，再执行 `pack-fs-img.sh`；没有它时脚本会跳过 busybox，其余程序照常注入。

在 rCore 命令行里依次执行：

```text
min_raw
min_std hello world
min_eno
min_file
min_proc
usertests
busybox echo hello
busybox cat /filex
busybox ls /
```

`min_file` 会创建 `/filex`，所以 `busybox cat /filex` 应在 `min_file` 之后执行（`2026-12-14-g4-clean.log` 的演示顺序就是这样）。`usertests` 会跑完整套件，耗时比前面几个单程序长。

基准的复现步骤单独写在 [project/bench/README.md](../bench/README.md)：它需要把 `syscall_bench.rs` 复制到 `user/src/bin/` 后构建，基线还需要用 `9c8ad8f4` 的 worktree 构建内核。基准数据是手工整理到 `2026-12-14-g42-bench-summary.log` 的，三次原始输出分别保存在两个 `bench-*.log` 文件中。

## 6. 原始证据索引

所有日志都在 [`project/evidence/`](../evidence)。部分日志含有 ANSI 颜色转义，按纯文本查看即可。

| 文件 | 内容 |
| --- | --- |
| `2026-10-07-minraw-sigill.log` | 立项前最小 Linux 程序触发 `Illegal Instruction` 的现场 |
| `2026-10-07-scripted-flow.log` | 立项前手工跑通的交叉编译、打包、启动流程 |
| `2026-12-03-minraw-ok.log` | 按页内偏移装载之后，`min_raw` 第一次正常输出 |
| `2026-12-03-regression-smoke.log` | 装载修复后的 rCore 原有程序冒烟回归 |
| `2026-12-13-m2-minraw-regression.log` | 6 参数入口和 ABI 分派之后的 `min_raw` 回归 |
| `2026-12-13-m2-minstd-ok.log` | `min_std` 启动栈和参数输出 |
| `2026-12-13-m2-enosys.log` | 9999 号调用返回 `-ENOSYS`、内核继续运行 |
| `2026-12-13-m2-usertests.log` | 第二阶段结束时的 `usertests` |
| `2026-12-14-g3-minfile.log` | 文件类调用测试 |
| `2026-12-14-g3-regression.log` | 文件改动后的回归 |
| `2026-12-14-g3-usertests.log` | 文件改动后的 `usertests` |
| `2026-12-14-g4-clean.log` | 最终演示的干净输出（`min_file`、busybox 三个命令） |
| `2026-12-14-g4-trace.log` | 打开轨迹开关后的最小程序、进程和文件调用细节 |
| `2026-12-14-g4-host-compare.log` | `echo`、`cat`、`ls` 的主机/rCore 对照说明 |
| `2026-12-14-g4-ls-host.txt` | 主机 busybox `ls /` 的 66 行输出 |
| `2026-12-14-g4-ls-rCore.txt` | rCore 中 busybox `ls /` 的 66 行输出 |
| `2026-12-14-g4-regression.log` | 最终版本对五个 Linux 测试程序的回归 |
| `2026-12-14-g4-usertests.log` | 最终版本的 `usertests`，结尾为 `Usertests passed!` |
| `2026-12-14-g42-bench-baseline.log` | 基线的三次 `BENCH_MS` |
| `2026-12-14-g42-bench-current.log` | 当前版本的三次 `BENCH_MS` |
| `2026-12-14-g42-bench-summary.log` | 基准方法、原始数据和结论 |
| `2026-12-14-openspec-validate.log` | OpenSpec 规格检查结果 |

## 7. 没有覆盖什么

- 只验证了 QEMU / rCore-Tutorial 的 `virt` 机器，没有在 K210 开发板上运行。
- busybox 只验收了 `echo`、`cat`、`ls /`，没有逐个测试其他 applet，也没有验证 shell 脚本和复杂管道。
- 没有动态链接程序、Linux 线程、真实信号处理、文件映射、目录创建/删除和当前工作目录的验收；这些在 [design.md](design.md) 的“已知边界”里逐项列出。
- 系统调用覆盖按 37 个进入分派表的调用号统计，不代表 Linux 系统调用全集；其中实际实现、最小桩和 `-ENOSYS` 的数量与含义见 [design.md](design.md) 第 5 节。
- 性能只测了 `getpid` 密集调用的 3 次运行；没有在 K210 或不同 QEMU 版本上测，也没有覆盖文件 I/O 吞吐。
- `usertests` 里的 9 个失败用例是上游有意设计的负向用例，不能把其中的 panic 当作回归失败。
