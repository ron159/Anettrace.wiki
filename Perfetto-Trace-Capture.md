# Perfetto 采集与环形缓冲

设备端直采生成系统与 Anettrace 网络联合 `.pftrace`；也可仅采系统，或单独导出网络 JSONL 后在主机转换合并。网络采集命令在设备 root shell 中执行。

## 固定时长

```sh
./anettrace --capture-trace --uid 10187 --duration 15 \
  --output /data/local/tmp/app-network.pftrace
```

默认时长 10 秒、系统 profile 为 `full`、网络展示为精简模式。`--output` 接受尚不存在的文件或已有目录；省略时生成带时间戳的文件。拉取后用 [Perfetto UI](https://ui.perfetto.dev/) 打开：

```sh
adb pull /data/local/tmp/app-network.pftrace .
```

## 网络展示与系统数据源

| 选项 | 内容 |
| --- | --- |
| 默认精简 | Socket 创建/关闭、应用调用、TCP 状态与关键收发包 |
| `--trace-tags` 极简 | Socket 创建、应用调用和关键包；保留参数，隐藏箭头及重复概览 |
| `--trace-detail` 详细 | 展开探针目录注册且设备可挂载的网络阶段 |
| `--trace-profile full` | 系统调度、atrace/Binder、CPU/GPU 与进程数据 |
| `--trace-profile sched` | 系统调度基础数据 |

`--trace-tags` 与 `--trace-detail`、`--connect-diagnostics` 互斥。系统 profile 与网络粒度独立；`--detail` 仅增加字段，`--force` 放宽范围检查并保留现有过滤条件。关联 ID、系统调用轨道及 SQL 见 [[链路分析|Perfetto-Chain-Analysis]]。

## 自定义系统配置

```sh
./anettrace --capture-trace --uid 10187 --duration 15 \
  --perfetto-config /data/local/tmp/perfetto_cfg.pbtxt \
  --output /data/local/tmp/custom.pftrace
```

`--perfetto-config` 与 `--trace-profile` 互斥。配置为设备上的可读非空普通文件，最多 4 MiB；顶层 `duration_ms` 被忽略，采集窗口统一由 Anettrace 管理。需要调度分析时应包含调度与进程数据源。

## 环形抓取

```sh
./anettrace --capture-trace --ring-buffer --uid 10187 \
  --duration 30 --output /data/local/tmp/recent.pftrace
```

持续运行，Ctrl+C 或 SIGTERM 后保存最近 30 秒。系统使用 Perfetto ring buffer，网络事件环最多 64 MiB；高流量可能使实际窗口短于指定值，日志会提示覆盖。增加过滤或减少网络粒度可降低事件量。不要用 SIGKILL 结束需要保存的采集。

可同时显示流量：

```sh
./anettrace --traffic-ui --capture-trace --ring-buffer \
  --duration 30 --proto tcp --uid 10187 \
  --output /data/local/tmp/traffic.pftrace
```

`--traffic` 也支持联合采集，两者仍只接受协议、UID、TID 过滤。

## 仅系统采集（无需 root）

在有系统 Perfetto 权限的 `adb shell` 中：

```sh
./anettrace --capture-trace --system-trace-only --duration 10 \
  --output /data/local/tmp/system.pftrace
```

不检查 root、不加载 BPF、不导出 Anettrace 网络事件。可用 `--trace-profile` 或 `--perfetto-config` 选择数据源，也支持 `--ring-buffer`；不接受 UID/TID、报文过滤、traffic 或网络分析选项。普通 Android 应用身份不一定拥有所需权限。

Android 配置和系统临时 trace 分别使用 `/data/misc/perfetto-configs` 与 `/data/misc/perfetto-traces`，完成后复制到调用者可写的 `--output` 并清理临时文件。自定义配置可放在 `/data/local/tmp`。

支持 `--notify-fd` 的 Perfetto 等待数据源启动确认；旧版本自动进入前台兼容采集，提示无法确认数据源就绪，时长从进程启动计算。能力探测失败或已经支持该选项时的确认失败仍报错。

## 网络 JSONL 与合并

设备端：

```sh
./anettrace --uid 10187 --perfetto-events /data/local/tmp/events.jsonl --duration 15
```

主机端，在源码仓库中运行：

```sh
python3 -m venv .venv
.venv/bin/pip install -r tools/requirements-perfetto.txt
.venv/bin/python tools/anettrace_to_perfetto.py events.jsonl network.pftrace
.venv/bin/python tools/merge_trace_with_anettrace.py system.pftrace network.pftrace combined.pftrace \
  --trace-processor /path/to/trace_processor_shell
```

转换器支持 `--trace-tags`。JSONL 只含网络事件，调度状态来自系统 trace。`--perfetto-events` 与直采、traffic 互斥。

## 主机编排

```sh
python3 tools/capture_android_trace.py --package com.example.app \
  --anettrace ./anettrace --profile sched --duration 15 --out output/app-flow
```

主机 `--profile` 为 `sched/light/full/long/none`，默认 `sched`；有别于设备端的 `full/sched`。支持明确的 `--root-command 'su -c'`、simpleperf、外部命令、manifest 和完整性校验；输出目录需为新目录或空目录。应用过滤、直接唤醒与早期 RX 见 [[应用链路采集|Application-Flow-Capture]]；报告入口见 [[离线报告|Network-Performance-Report]]。
