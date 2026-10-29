# 编译与设备要求

Anettrace 的可执行文件能否启动、某个 BPF 程序能否加载、目标内核是否存在某个 trace 点，是三个不同层次。请同时验证构建产物、权限和目标设备能力。

## 运行要求

基础要求：

- eBPF 网络追踪需要 root 权限；
- 安全策略允许 BPF program load/attach 和必要的内核文件访问；
- 默认 CO-RE 构建可读取 `/sys/kernel/btf/vmlinux`；
- KPROBE 路径需要 `KPROBES`/`KPROBE_EVENTS`；
- fentry/fexit 路径需要 BPF TRACING、BPF trampoline 和目标函数 BTF；
- Perfetto 直采需要 Android 设备提供 `/system/bin/perfetto`；
- tracefs 可位于 `/sys/kernel/tracing` 或 `/sys/kernel/debug/tracing`。

`--capture-trace --system-trace-only` 仅需设备 Perfetto 权限，不要求 root/BTF/BPF。主机离线分析需 Python 3.10+、Skill 依赖和 Trace Processor，无需设备。

设备快速检查：

```shell
uname -m
id
ls -l /sys/kernel/btf/vmlinux
mount | grep -E 'debugfs|tracefs'
test -x /system/bin/perfetto && /system/bin/perfetto --version
```

某个 trace 目标不存在时，Anettrace 可能跳过它或直接报能力错误。用下面命令查看当前内核实际可用集合：

```shell
sudo ./src/anettrace -t '?'
```

## Linux 默认 CO-RE 构建

Ubuntu/Debian 依赖：

```shell
sudo apt update
sudo apt install -y \
  clang gcc llvm make pkg-config python3 python3-yaml \
  libbpf-dev libelf-dev libzstd-dev zlib1g-dev
```

构建与源码契约测试：

```shell
make clean
make -j$(nproc) all
./src/anettrace --version
./tests/source-contracts.sh
```

显式指定 bpftool：

```shell
make BPFTOOL=/absolute/path/to/bpftool all
```

## 无 BTF 内核的兼容构建

```shell
make clean
make KERNEL=/path/to/target-kernel COMPAT=1 all
```

`COMPAT=1` 会启用 `NO_BTF`、`NO_GLOBAL_DATA` 和 `INLINE`。该产物与构建时指定的目标内核结构紧密绑定，不应作为跨设备、跨内核的通用二进制发布。

## Android arm64 静态构建

在 arm64 Linux 环境或 arm64 容器/QEMU 中准备 libbpf 静态库和 bpftool：

```shell
make clean
make BPFTOOL=/absolute/path/to/bpftool \
  STATIC=1 TARGET_PLATFORM=android-arm64 all
make BPFTOOL=/absolute/path/to/bpftool \
  STATIC=1 TARGET_PLATFORM=android-arm64 pack
```

v0.8.13 默认归档名：

```text
output/anettrace-0.8.13-android-arm64-dual.tar.bz2
```

CI 的依赖、静态链接检查、打包和校验和步骤见 [build-android-arm64.yml](https://github.com/ron159/Anettrace/blob/v0.8.13/.github/workflows/build-android-arm64.yml)。

## 安装和普通打包

```shell
# 安装二进制、man page 与 bash completion
sudo make PREFIX=/ install

# 生成 output/anettrace-<version>-<platform>-<type>.tar.bz2
make pack
```

## Android smoke test

```shell
adb push src/anettrace /data/local/tmp/anettrace
adb push tests/android-smoke.sh /data/local/tmp/android-smoke.sh
adb shell chmod 0755 /data/local/tmp/anettrace /data/local/tmp/android-smoke.sh
adb shell su -c '/data/local/tmp/android-smoke.sh /data/local/tmp/anettrace'
```

Smoke test 会检查权限、BTF、CLI 契约，并尝试最小 ICMP 追踪。通过 smoke 只能证明这些检查在当前时刻通过，不能替代具体应用流量、不同网络制式、休眠/唤醒或 vendor SELinux 场景的验证。

## 分支选择

- `master`：推荐使用；双后端路径，包含 KPROBE 兼容、TRACING monitor、线程流量、Perfetto 直采与 TCP connect 诊断。
- `android-tracing`：实验分支；以 BTF/TRACING 为基线，面向具备 fentry/fexit 和 trampoline 的较新 Android 内核，不在进程内回退到 KPROBE。

一般用户直接使用 `master` 对应的正式 Release。只有在明确研究纯 TRACING backend 时才选择实验分支。

## 发布资产

[v0.8.13 Release](https://github.com/ron159/Anettrace/releases/tag/v0.8.13) 包含：

- `anettrace-0.8.13-android-arm64-dual`：可直接推送的 Android 二进制；
- `anettrace-0.8.13-android-arm64-dual.tar.bz2`：Android 归档；
- `anettrace-0.8.13-host-tools.tar.bz2`：主机工具；
- `anettrace-0.8.13-connect-workload-android-arm64`：建连诊断验收 workload；
- `anettrace-0.8.13-sbom.cdx.json`：CycloneDX SBOM；
- `SHA256SUMS`：发布资产校验和。
