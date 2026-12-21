# 设计说明：rCore 的 Linux ABI 兼容层

> 本文对应代码提交 `afd0db7a`（2026-12-14）。测试结果和原始日志见 [验证报告](verification.md)，立项前的排查过程见 [可行性验证](feasibility.md)。

## 1. 目标和约束

rCore-Tutorial-v3 的用户程序用 `riscv64gc-unknown-none-elf` 编译，使用自己的链接脚本和系统调用约定；Linux 程序按 RISC-V Linux ABI 编译。两者的系统调用号、参数寄存器、启动栈布局都不一样。

这个项目的目标不是把 rCore 改成 Linux，而是让同一个内核能按进程运行两套约定：

- 用普通 RISC-V Linux 工具链编译的静态程序，不修改二进制，能在 rCore 里启动、打印、读写文件、创建和等待子进程；
- rCore 原有的 59 个用户程序和 `usertests` 不修改，行为不变；
- 未实现的 Linux 调用只影响调用它的进程，不能让内核崩溃。

约束来自现有内核：rCore 没有动态加载器，文件系统是教学用的 easy-fs，只支持根目录下的简单文件操作。因此本项目只做静态程序和绝对路径，也不追求覆盖 Linux 的全部系统调用。具体边界见第 8 节。

## 2. 进程级 ABI 与系统调用入口

两套约定的调用号有大量重叠，含义却不同。例如 Linux 的 `dup` 是 23，rCore 的 `dup` 是 24；Linux 的 56 号是四参数的 `openat`，rCore 的 56 号是两参数的 `open`。因此不能只看调用号决定语义。

我们在 `ProcessControlBlockInner` 里加了一个 `abi: Abi` 字段，取值为 `RCore` 或 `Linux`。它是进程的属性：fork 出的子进程继承父进程的 ABI，`execve` 加载新映像时把 ABI 设为 `Linux`；rCore 的 `exec` 则去读文件系统里的 `.linux-abi` 清单。

系统调用入口在 [`os/src/trap/mod.rs`](../../os/src/trap/mod.rs)。陷阱处理程序从 `sepc` 后移 4 字节，取 `a7` 作为调用号，取 `a0` 到 `a5` 作为六个参数，调用 `syscall()`，再把返回值放回 `a0`。扩展成六个参数后，原有程序只用前三个参数，行为不变：

```rust
let result = syscall(
    cx.x[17],
    [cx.x[10], cx.x[11], cx.x[12], cx.x[13], cx.x[14], cx.x[15]],
);
cx.x[10] = result as usize;
```

[`os/src/syscall/mod.rs`](../../os/src/syscall/mod.rs) 根据当前进程的 `abi` 选择分派函数：

```rust
pub fn syscall(syscall_id: usize, args: [usize; 6]) -> isize {
    let abi = current_process().inner_exclusive_access().abi;
    match abi {
        Abi::RCore => syscall_rcore(syscall_id, args),
        Abi::Linux => syscall_linux(syscall_id, args),
    }
}
```

### `.linux-abi` 清单

镜像打包脚本 [project/scripts/pack-fs-img.sh](../scripts/pack-fs-img.sh) 在生成文件系统镜像时，会写一个隐藏的 `.linux-abi` 文件，每行是一个按 Linux 约定启动的程序名。rCore 的 `exec` 打开这个文件，按行匹配；匹配到就把新进程的 ABI 设为 `Linux`，否则保持 `RCore`。

这个文件是打包时生成的，Linux 二进制本身没有改动。它相当于一个最小的 binfmt 注册：优点是显式、不会误判，缺点是新程序需要进清单，而不是内核根据 ELF 自动识别。当前只把它当作原型机制，后面可以改成 `exec` 参数里的 ABI 标志或 ELF 里的标记。

## 3. 装载

ELF 程序头要求每个 `PT_LOAD` 段的文件偏移和虚拟地址除以页大小后同余，但并不要求虚拟地址按页对齐。`min_raw` 的执行段就是这样：

| 段 | 文件偏移 | 内存地址 | 页内偏移 |
| --- | --- | --- | --- |
| LOAD 1 | `0x000` | `0x10000` | 0 |
| LOAD 2（执行段） | `0x200` | `0x11200` | `0x200` |

rCore 原来的装载代码直接把文件内容从页首开始拷贝，并且假设段从页边界开始。对 rCore 自己编译的程序来说这个假设一直成立，因为 `user/src/linker.ld` 让段按页对齐；对 Linux 程序来说不成立。`min_raw` 的代码被写到页首，入口处变成空白，CPU 报 `Illegal Instruction`。

[`os/src/mm/memory_set.rs`](../../os/src/mm/memory_set.rs) 现在这样做：

1. 段映射到 `[p_vaddr, p_vaddr + p_memsz)`；
2. 计算 `page_offset = p_vaddr % PAGE_SIZE`；
3. 用 `push_with_offset` 把文件内容写进第一页的 `page_offset` 位置，后面的页从页首写；
4. 调用 `copy_data` 时，第一页只拷贝 `PAGE_SIZE - page_offset` 字节，剩下来自同一个文件段的字节继续写入后续页。

`from_elf` 原来只返回入口地址和用户栈基址，现在返回 `ElfInfo`，包含入口、`brk`、用户栈基址、程序头地址和数量、程序头大小。`brk` 取所有装载段的最大结束地址；用户栈基址和 `brk` 之间留出 `USER_HEAP_GAP`，让 Linux 的堆有机会在撞到栈之前增长。

静态链接的 Linux 程序有两种常见形式：

- `ET_EXEC`：虚拟地址已经是绝对地址，load bias 为 0；
- `ET_DYN`（static-pie）：虚拟地址以 0 为基准，需要整体平移到内核选的 load bias。

Alpine 的 `busybox.static` 是第二种。装载器现在对 `ET_DYN` 使用 `0x10000` 的 load bias，并把这个值加到段地址、入口地址和 `AT_PHDR` 上。内核不处理重定位表；static-pie 自己的启动代码根据 `AT_PHDR` 等辅助向量完成相对重定位。选 `0x10000` 是为了让虚拟地址 0 保持不映射，同时给程序留出可用的低地址空间。

程序头本身不一定单独映射，通常被包含在某个 `PT_LOAD` 段里。`from_elf` 检查 `e_phoff` 落在哪个可装载段的文件范围内，再算出它在内存中的地址，作为 `AT_PHDR` 返回给启动代码。

## 4. 启动栈

Linux 进程在进入用户入口前，用户栈顶必须是这个布局：

```text
高地址
  │  argv、envp 的字符串；16 字节 AT_RANDOM
  │  auxv: (type, value) 对 ... AT_NULL
  │  envp 指针 ... NULL
  │  argv 指针 ... NULL
sp ──► argc
低地址
```

`sp` 必须 16 字节对齐。musl 的启动代码从 `sp` 读 `argc`，从后面读 `argv`、`envp` 和 `auxv`；`AT_PHDR`、`AT_ENTRY`、`AT_PAGESZ`、`AT_RANDOM` 等都在 `auxv` 里。rCore 原来的启动代码只把 `argv` 数组放在栈上，同时用寄存器传 `argc` 和 `argv`，并不写 `argc` 到栈顶，所以 `min_std` 启动时会读到错误的数据。

[`os/src/task/process.rs`](../../os/src/task/process.rs) 里保留了两条路径：

- `init_rcore_stack`：原有 rCore 约定，`argc` 和 `argv` 仍然通过寄存器和栈传递；
- `init_linux_stack`：按上面的布局，把字符串和 `AT_RANDOM` 写到栈顶以下，再从高地址到低地址写 `auxv`、`envp`、`argv`、`argc`，返回 `sp` 和 `argv_base`。

`init_linux_stack` 填充的辅助向量包括 `AT_PHDR`、`AT_PHENT`、`AT_PHNUM`、`AT_PAGESZ`、`AT_ENTRY`、`AT_UID`/`AT_GID` 等、`AT_CLKTCK`、`AT_RANDOM`、`AT_EXECFN` 和 `AT_NULL`。其中 `AT_RANDOM` 目前是固定的 16 字节，只保证可读；它不是密码学随机数。`AT_PHDR`、`AT_ENTRY` 使用装载阶段返回的地址，已经包含 load bias。

进程执行新映像时，`Process::exec` 先替换地址空间，再根据 `abi` 选择启动栈，最后设置陷阱上下文的入口和 `sp`。`execve` 传入的 `argv`/`envp` 会在这一步被复制到新进程的用户栈；从 shell 执行的 `exec` 没有环境变量，传给 Linux 程序的就是空 `envp`。

## 5. Linux 系统调用层

Linux 兼容调用在 [`os/src/syscall/linux.rs`](../../os/src/syscall/linux.rs)。当前有 37 个调用号进入分派表。按实现程度分，它们不是一回事：

### 有实际处理（25 个）

| 类别 | 调用号（名） |
| --- | --- |
| 文件 | 17 `getcwd`、23 `dup`、25 `fcntl`、56 `openat`、57 `close`、61 `getdents64`、62 `lseek`、63 `read`、64 `write`、66 `writev`、79 `newfstatat`、80 `fstat` |
| 进程与环境 | 93 `exit`、94 `exit_group`、96 `set_tid_address`、113 `clock_gettime`、135 `rt_sigprocmask`、163 `getrlimit`、172 `getpid`、173 `getppid`、220 `clone`、221 `execve`、260 `wait4` |
| 内存 | 214 `brk`、222 `mmap` |

这 25 个里有不少是按现有内核能力做的子集，不是完整的 Linux 语义：

- `getcwd` 永远返回 `/`；内核还没有进程级当前工作目录。
- `fcntl` 支持 `F_DUPFD`/`F_DUPFD_CLOEXEC`（直接调用 `dup`）和 `F_GETFD`/`F_SETFD`/`F_GETFL`/`F_SETFL`（返回 0），其他命令返回 `-EINVAL`。
- `openat` 支持绝对路径和 `AT_FDCWD`；相对路径按根目录解析，非 `AT_FDCWD` 的目录文件描述符暂不支持。标志只转换读写模式、`O_CREAT`、`O_TRUNC`，`O_APPEND` 和 `mode` 还没有实现。
- `getdents64` 按 64 位 Linux `struct linux_dirent64` 的字段顺序（`d_ino`、`d_off`、`d_reclen`、`d_type`、名字）打包，`d_reclen` 按 8 字节对齐；它从文件 offset 开始返回，支持分批读取。
- `fstat`/`newfstatat` 写 128 字节的 RISC-V 64 位 `struct stat`，目前填了设备、inode、mode、链接数、uid/gid、文件大小、块大小和块数；大部分字段是固定值。
- `writev` 把多个用户缓冲拼成一个 `UserBuffer`，交给现有的文件写路径。
- `clone` 只支持 fork 类调用（见第 6 节）；`execve` 会读取路径、`argv`、`envp` 并加载 ELF；`wait4` 支持阻塞等待和 `WNOHANG`，不处理 `rusage`。
- `brk` 只增不减；`mmap` 只支持匿名映射，忽略地址提示和 `MAP_FIXED`。
- `clock_gettime` 忽略 `clockid`，返回内核计时器从启动到现在的毫秒数；`getrlimit` 固定返回 8 MiB；`set_tid_address` 返回进程号；`rt_sigprocmask` 只把旧的阻塞掩码写成空。

### 返回成功但没有实际动作（10 个）

`73 set_robust_list`、`130 tkill`、`132 sigaltstack`、`134 rt_sigaction`、`174` 到 `177`（`getuid`/`geteuid`/`getgid`/`getegid`）、`215 munmap`、`226 mprotect`。

这些调用大多出现在 musl 和 busybox 的启动路径里，启动代码只检查返回值是否为 0；当前 rCore 没有完整的 Linux 信号和内存映射回收模型，所以先让它们返回成功，让程序继续走到验收需要的路径。它们不代表相应的 Linux 语义已经实现。

### 明确返回 `-ENOSYS`（2 个）

`179 sysinfo`、`216 mremap`。

这两个调用没有被启动和验收路径依赖；`syscall_linux` 的默认分支也会对所有未列出的编号返回 `-ENOSYS`。

### 24 项启动基线

立项时从 `min_std` 反汇编扫出过 24 个调用号。这 24 项现在都在分派表里，但其中 `sysinfo`、`mremap` 仍然是 `-ENOSYS`，`tkill`、`sigaltstack`、`rt_sigaction`、`munmap`、`mprotect` 是空实现。`min_std` 能启动、打印参数并退出，说明它实际依赖的调用返回值和副作用已经足够；这不等价于 24 个调用都实现了完整语义。这一点在阅读本项目的“系统调用覆盖”时需要注意。

### 错误返回

Linux 约定失败返回 `-errno`。`syscall_linux` 里能明确的路径会直接返回相应错误，例如 `openat` 找不到文件返回 `-ENOENT`，`lseek` 对不可定位的文件返回 `-ESPIPE`，参数错误返回 `-EINVAL`。对于直接复用 rCore 旧实现的 `read`/`write`/`close`，目前用一个 `linux_result` 把通用的 `-1` 转成 `-EBADF`；这个转换比较粗，后续需要让每个调用返回精确的错误码。

## 6. 文件、进程和内存

### 文件系统

easy-fs 的 `Inode` 原来只有查找、创建、列目录、读写和清空。Linux 的 `fstat` 需要文件大小和类型，`ls` 需要目录项和类型，`lseek` 需要移动文件内偏移。为此：

- [`easy-fs/src/vfs.rs`](../../easy-fs/src/vfs.rs) 给 `Inode` 加了 `size()`、`is_dir()` 和 `readdir()`。`readdir()` 返回 `(名字, inode 号, 是否目录)`；父目录的块缓存锁释放之后才去查子 inode 的类型，避免多个 inode 共享同一个磁盘块时嵌套加锁。
- [`os/src/fs/mod.rs`](../../os/src/fs/mod.rs) 的 `File` trait 加了 `seek`、`metadata`、`readdir`、`set_offset`，对管道、stdin/stdout 等文件给默认实现。
- [`os/src/fs/inode.rs`](../../os/src/fs/inode.rs) 的 `OSInode` 实现这些方法，另外允许打开根目录本身（`ls /` 需要），并在 `list_apps` 里隐藏以点开头的文件，避免 `.linux-abi` 出现在程序列表里。

### 进程

Linux 的 `clone` 在本次实现里只覆盖 fork 类调用：

```rust
fn sys_clone(flags: usize, child_stack: usize) -> isize {
    const CLONE_VM: usize = 0x100;
    const CLONE_THREAD: usize = 0x10000;
    if flags & (CLONE_VM | CLONE_THREAD) != 0 || child_stack != 0 {
        return -ENOSYS;
    }
    sys_fork()
}
```

`fork` 复制父进程的地址空间、文件描述符表和 ABI；`execve` 读取新映像和 `argv`/`envp`，替换地址空间并把 ABI 设为 Linux；`wait4` 回收子进程的退出状态。`min_proc` 走的就是这条路径：`clone(SIGCHLD)`、子进程 `execve(/min_eno)`、父进程 `wait4`。

`exit` 和 `exit_group` 都接到 rCore 原有的进程退出路径。由于当前每个进程只有一个主线程，`exit_group` 和 `exit` 等价。

### 内存

`brk` 以进程的 `program_break` 为堆顶，按页向上映射新的 `MapArea`；`heap_limit` 是用户栈底，超过它时拒绝增长。缩小 `brk` 现在直接返回旧值，不解除映射，避免以后再次增长时重复映射同一段地址。

`mmap` 只处理匿名映射：`fd == -1` 或带 `MAP_ANONYMOUS`；带 `MAP_ANONYMOUS` 时要求 `offset` 为 0。每次从 `mmap_base`（初始为 `0x4000_0000`）向上分配页并映射；`addr` 只当提示，当前忽略，`MAP_FIXED` 也不支持。`munmap` 和 `mprotect` 返回成功但不改变页表；`mremap` 返回 `-ENOSYS`。

## 7. 设计取舍

| 决策 | 备选方案 | 选择和原因 | 代价 |
| --- | --- | --- | --- |
| 在进程 PCB 中记录 ABI | 把 59 个 rCore 程序全部迁移到 Linux 约定 | 原有程序不动，回归面小；两套约定长期共存 | 每次系统调用多读一个字段；ABI 只在进程粒度，不能同一进程里混用 |
| 用 `.linux-abi` 清单选择 ABI | 内核根据 ELF 类型/属性自动判断 | 显式可控，不改 Linux 二进制；rCore 自己的程序也是 RISC-V ELF，自动判断需要额外标记 | 新程序必须进清单，不是通用 binfmt |
| 按页内偏移装载段 | 用自定义链接脚本重新链接 Linux 程序 | 目标是运行未经修改的程序；`min_raw` 的页内偏移就是反例 | 装载器要处理每一段的偏移，逻辑比原来复杂 |
| 支持 `ET_DYN` 的 load bias，让程序自举重定位 | 把 static-pie 重新链接成 `ET_EXEC` | Alpine busybox 就是 static-pie，重新链接等于修改发行版程序 | 要算 `AT_PHDR`、入口和所有段地址；内核不实现重定位 |
| 未实现调用返回 `-ENOSYS` | 保持原来的 `panic` | 一个缺失调用不应该让整个内核崩掉，开发时可以逐个补 | 调用方必须处理错误；早期要补的调用会逐步暴露 |
| 文件系统只补最小元数据 | 引入完整的 Linux 元数据模型 | easy-fs 的磁盘格式和教学定位都有限，先满足 `fstat`/`ls` | 没有 cwd、建目录、删除，`stat` 大部分字段是占位值 |
| 保留 rCore 的原有分派路径 | 用统一的新系统调用框架替换原路径 | 原有 59 个程序和 `usertests` 可以逐项回归；改动集中在入口 | 代码里存在两套调用表和两套命名 |

## 8. 已知边界和没有做的事

- **动态链接**：只支持静态可执行文件；没有动态加载器，也没有共享库、`ld.so`、glibc 的启动路径。验收用的 busybox 是 musl 的 static-pie。
- **当前工作目录**：没有进程级 cwd；`getcwd` 返回 `/`，相对路径按根目录解析；非 `AT_FDCWD` 的相对路径打开返回 `-ENOSYS`。验收命令使用 `/filex` 和 `ls /`。
- **目录和删除**：没有 `mkdir`、`rmdir`、`unlink`、`rename`；easy-fs 也没有删除能力。
- **线程和信号**：`clone` 不支持创建线程；进程 `exec` 也假设只有一个线程。Linux 信号只覆盖启动路径上的最小返回，`rt_sigaction` 不安装处理器，`tkill` 不发送信号。rCore 原有信号模型仍是进程级位图。
- **内存映射**：`mmap` 只支持匿名映射；文件映射、`MAP_FIXED`、`MAP_SHARED`、`mprotect` 的权限变更、`munmap` 的回收都未实现。`brk` 只增不减，`mremap`/`sysinfo` 返回 `-ENOSYS`。
- **错误码和元数据**：`read`/`write`/`close` 的通用错误转换不够细；`fcntl`、`getrlimit`、`clock_gettime` 等只实现了子集。`AT_RANDOM` 是固定内容。
- **ABI 选择**：显式清单，不是自动识别；`exec` 路径和 `execve` 路径的 ABI 规则不同，清单需要打包脚本维护。
- **验证范围**：只在 QEMU / rCore-Tutorial 环境验证，没有在 K210 上运行；busybox 只验收了 `echo`、`cat`、`ls /` 三个命令，不代表全部 applet 都可用。

## 9. 代码导读

| 文件 | 看什么 |
| --- | --- |
| [`os/src/task/process.rs`](../../os/src/task/process.rs) | `Abi`、`ProcessControlBlockInner` 的 `abi`/`program_break`/`heap_limit`/`mmap_base`、`init_rcore_stack`/`init_linux_stack`、`exec`/`fork` |
| [`os/src/mm/memory_set.rs`](../../os/src/mm/memory_set.rs) | `ElfInfo`、`from_elf`、`push_with_offset`、`copy_data` 的页内偏移处理、`ET_DYN` load bias |
| [`os/src/trap/mod.rs`](../../os/src/trap/mod.rs) | 用户态系统调用的六个参数和返回值写回 |
| [`os/src/syscall/mod.rs`](../../os/src/syscall/mod.rs) | 按进程 ABI 选择 `syscall_rcore`/`syscall_linux` |
| [`os/src/syscall/linux.rs`](../../os/src/syscall/linux.rs) | 37 个 Linux 调用号、错误转换、`struct stat`/`dirent64` 的字节布局 |
| [`os/src/syscall/process.rs`](../../os/src/syscall/process.rs) | `do_exec`、`linux_abi_requested`（`.linux-abi` 清单）、`execve` |
| [`os/src/fs/mod.rs`](../../os/src/fs/mod.rs)、[`os/src/fs/inode.rs`](../../os/src/fs/inode.rs)、[`easy-fs/src/vfs.rs`](../../easy-fs/src/vfs.rs) | `File` trait 的新方法和 easy-fs 的元数据/目录项 |
| [`os/src/config.rs`](../../os/src/config.rs) | `USER_HEAP_GAP`、内核堆大小 |
| [`project/programs`](../programs) | 5 个 Linux 测试程序，分别覆盖最小启动、标准库、错误返回、文件、进程 |
| [`project/bench`](../bench) | 系统调用耗时基准 |

## 10. 后续可以补的方向

顺序上先补用户可见的语义，再补完整度：

1. 进程级 cwd 和相对路径解析，支持 `chdir`、`mkdir`、`unlink`；
2. 让 `munmap`、`mprotect` 和文件映射 `mmap` 真正修改页表，支持 `MAP_FIXED`；
3. 补齐 Linux 线程和信号路径，至少让 busybox 的常见 applet 不依赖空实现；
4. 更精确的 `-errno`、`stat` 字段和 `O_APPEND`，并把 `.linux-abi` 清单换成可扩展的 ABI 标记；
5. 在 K210 板上做一次启动验证，检查大内存映像和页内偏移装载的稳定性。
