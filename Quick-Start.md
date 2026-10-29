# 快速开始

本页分别给出 Android 正式版和 Linux 源码构建的最短路径。完整参数和约束见 [[CLI 完整参考|CLI-Reference]]。

## Android：使用 v0.8.13 正式版

### 1. 下载并校验

Release 提供可直接推送的 Android arm64 dual 二进制、压缩包、主机工具、测试 workload、SBOM 和校验和：

```shell
curl -fLO https://github.com/ron159/Anettrace/releases/download/v0.8.13/anettrace-0.8.13-android-arm64-dual
curl -fLO https://github.com/ron159/Anettrace/releases/download/v0.8.13/SHA256SUMS
grep 'anettrace-0.8.13-android-arm64-dual$' SHA256SUMS | shasum -a 256 -c -
```

校验值以同一 Release 的 `SHA256SUMS` 为准。

### 2. 推送到设备

```shell
adb push anettrace-0.8.13-android-arm64-dual /data/local/tmp/anettrace
adb shell chmod 0755 /data/local/tmp/anettrace
adb shell /data/local/tmp/anettrace --version
adb shell /data/local/tmp/anettrace -h
```

期望版本前缀为 `Anettrace 0.8.13`，架构为 `android-arm64`，构建类型为 `dual`。

### 3. 确认设备能力（网络追踪）

```shell
adb shell uname -m
adb shell ls -l /sys/kernel/btf/vmlinux
adb shell mount | grep -E 'tracefs|debugfs'
adb shell which perfetto
```

运行追踪时设备 shell 必须拥有 root 权限。若 `adbd` 本身不是 root，请使用你已经信任并验证过的设备端方式，例如：

```shell
adb shell su -c '/data/local/tmp/anettrace --version'
```

Anettrace 和主机诊断脚本不会自动猜测或执行 `adb root`、`su` 或 Magisk 命令。

### 4. 第一次追踪

终端 A 启动 ICMP 跟踪：

```shell
adb shell su -c '/data/local/tmp/anettrace --proto icmp --count 4 --detail'
```

终端 B 产生流量：

```shell
adb shell ping -c 2 1.1.1.1
```

如果目标设备没有外网，可改为可达的局域网地址。`--count 4` 是事件/报文退出条件，不保证恰好对应两次 ping；不同内核可用跟踪点不同。

### 5. 抓取 Perfetto 文件

先查目标应用 UID：

```shell
adb shell dumpsys package com.example.app | grep userId
```

然后抓 15 秒：

```shell
adb shell su -c '/data/local/tmp/anettrace \
  --capture-trace --duration 15 --uid 10187 \
  --output /data/local/tmp/app-network.pftrace'
adb pull /data/local/tmp/app-network.pftrace .
```

用 [Perfetto UI](https://ui.perfetto.dev/) 打开 `.pftrace`。如需低开销抓取，添加 `--trace-profile sched`；如需展开可用网络探针，添加 `--trace-detail`；极简展示使用 `--trace-tags`。

### 6. 仅采集系统（无需 root）

在有系统 Perfetto 权限的 `adb shell` 中：

```sh
adb shell /data/local/tmp/anettrace --capture-trace --system-trace-only \
  --duration 10 --output /data/local/tmp/system.pftrace
adb pull /data/local/tmp/system.pftrace .
```

该模式不加载 BPF，也不接受 UID/TID 等网络过滤。系统数据源由 profile 或自定义配置决定。

### 7. 生成离线报告

在最新源码仓库中，使用 Python 3.10+：

```sh
python3 -m venv .venv
.venv/bin/pip install -r skills/anettrace-analysis/requirements.txt
.venv/bin/python skills/anettrace-analysis/scripts/network_report.py inspect app-network.pftrace
.venv/bin/python skills/anettrace-analysis/scripts/network_report.py analyze app-network.pftrace \
  --out report --serve --open
```

报告生成 HTML/JSON；交互筛选和 Perfetto 定位使用本地服务，Ctrl+C 停止。输入须包含 Anettrace 网络事件。AI 安装及离线 Trace Processor 用法见 [[独立分析 Skill|Analysis-Skill]]。

## Linux：从源码构建

### 1. 安装依赖

Ubuntu/Debian：

```shell
sudo apt update
sudo apt install -y \
  clang gcc llvm make pkg-config python3 python3-yaml \
  libbpf-dev libelf-dev libzstd-dev zlib1g-dev
```

### 2. 构建和自检

```shell
git clone https://github.com/ron159/Anettrace.git
cd Anettrace
make clean
make -j$(nproc) all
./src/anettrace --version
./tests/source-contracts.sh
```

若系统 `bpftool` 不合适，可用 `make BPFTOOL=/absolute/path/to/bpftool all` 指定。

### 3. 运行

```shell
sudo ./src/anettrace --diag --addr 192.0.2.10
sudo ./src/anettrace --drop --drop-stack
sudo ./src/anettrace --traffic --proto tcp --uid 1000 --interval 2
```

## 下一步

- 实时速率与历史：[[流量统计|Traffic-Statistics]]
- 分析已有轨迹：[[离线收发性能报告|Network-Performance-Report]]

- 想理解每个选项：[[CLI 完整参考|CLI-Reference]]
- 想判断该选哪个分析模式：[[报文追踪与分析模式|Packet-Tracing-and-Diagnostics]]
- Android 抓文件：[[Perfetto 抓取与环形缓冲|Perfetto-Trace-Capture]]
- 命令报错或没有事件：[[常见问题与排障|Troubleshooting]]
