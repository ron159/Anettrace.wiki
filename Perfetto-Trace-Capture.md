# Perfetto 抓取与环形缓冲

Anettrace 有三条不同的时间线输出路径：

| 路径 | 适用场景 | 输出 |
| --- | --- | --- |
| `--capture-trace` | Android 设备上直接抓系统与网络联合时间线 | 一个 `.pftrace` |
| `--capture-trace --ring-buffer` | 持续等待问题复现，只保留停止前 N 秒 | 一个尾部窗口 `.pftrace` |
| `--perfetto-events PATH` | 已有其他系统 trace 工具，只需要 Anettrace 网络事件 | JSONL，主机侧再转换/合并 |

终端逐事件的 `--trace TARGET` 是独立入口，不能与 `--capture-trace` 在同一进程组合。

## 直接抓固定时长

默认抓 10 秒，系统 profile 为 `full`，网络事件使用精简模式：

```shell
./anettrace --capture-trace --uid 10187
```

指定时长与文件：

```shell
./anettrace \
  --capture-trace \
  --duration 15 \
  --uid 10187 \
  --output /data/local/tmp/browser-network.pftrace
```

`--output` 可指向一个尚不存在的文件，或一个已经存在的目录。工具不会覆盖已有目标文件。若不指定，程序在当前目录生成带时间戳的 `anettrace-*.pftrace`。

抓取必须用 UID、精确 TID、地址、端口、协议等条件限定范围。仅 `--uid 0` 对 Perfetto 仍然过宽，需再加 `--pid` 或报文过滤；只有明确要抓全机时使用 `--force`。

## 环形缓冲：保存问题发生前的窗口

```shell
./anettrace \
  --capture-trace --ring-buffer \
  --duration 30 \
  --uid 10187 \
  --output /data/local/tmp/browser-network-ring.pftrace
```

环形模式的语义：

1. 进程持续运行，不会在 30 秒后自动退出。
2. `--duration 30` 表示最终最多保留停止前 30 秒。
3. 问题复现后按 Ctrl+C，或向进程发送 SIGTERM。
4. Anettrace 停止系统 Perfetto，裁剪网络事件，并原子生成最终文件。

系统侧使用 profile 自带的 Perfetto ring buffer；Anettrace 网络事件环最多占用 64 MiB。若事件速率太高导致缓冲提前覆盖，最终有效窗口可能短于 N 秒，程序会打印网络环覆盖警告。遇到这种情况应增加过滤、关闭 `--trace-detail`，或缩短保留窗口。

不要使用 SIGKILL；它不给进程收尾和生成最终文件的机会。

## 系统 profile 与网络粒度

```shell
# 较低系统开销：保留 sched/wakeup 等线程状态
./anettrace --capture-trace --trace-profile sched \
  --duration 15 --uid 10187 \
  --output /data/local/tmp/app-sched.pftrace

# 详细网络阶段：TCP/IP、qdisc、NIC、skb clone/free 等
./anettrace --capture-trace --trace-detail \
  --duration 15 --uid 10187 \
  --output /data/local/tmp/app-detail.pftrace
```

| 选项 | 改变什么 | 不改变什么 |
| --- | --- | --- |
| `--trace-profile full` | atrace/Binder、sched/wakeup、CPU/GPU 与进程统计 | 网络事件粒度 |
| `--trace-profile sched` | 仅保留低开销线程调度基础数据 | 网络事件粒度 |
| 默认精简网络模式 | Socket、TCP 状态、应用 I/O、TCP 关键包、UDP DNS/53 收发点 | 系统 profile |
| `--trace-detail` | 增加完整内核网络阶段 | 系统 profile |

## 同时显示流量

```shell
./anettrace --traffic --capture-trace --ring-buffer \
  --duration 30 --interval 2 --proto tcp --uid 10187 \
  --output /data/local/tmp/browser-network.pftrace
```

这是受支持的组合：前台按周期显示 `APP_TX_KB/APP_RX_KB`，后台静默记录网络与系统时间线。Ctrl+C 后会先输出最后一个流量窗口，再保存 trace。Traffic 过滤仍限于协议、UID 和精确 TID。

## 拉取并查看

```shell
adb pull /data/local/tmp/browser-network.pftrace .
```

在 [Perfetto UI](https://ui.perfetto.dev/) 打开文件。网络侧用 `tcp-N`、`dns-N` 或 `udp-N` flow lifetime track 展示；`flow_id` 串联同一 flow 的连续收发事件，详细模式下 `packet_id` 串联同一报文的内核阶段。网络事件保留真实执行线程，NAPI/softirq RX 不会被伪装成应用 reader 线程。

## 只导出网络 JSONL

如果系统 trace 已由其他工具抓取：

```shell
# 设备端；与系统 trace 使用相同时间窗口
./anettrace --uid 10000 \
  --perfetto-events /data/local/tmp/anettrace-events.jsonl \
  --duration 15
```

主机端安装项目锁定的 Perfetto Python 依赖并转换：

```shell
uv run --with perfetto==0.57.2 python tools/anettrace_to_perfetto.py \
  anettrace-events.jsonl anettrace.pftrace

uv run --with perfetto==0.57.2 python tools/merge_trace_with_anettrace.py \
  system.pftrace anettrace.pftrace combined.pftrace \
  --trace-processor /path/to/trace_processor_shell
```

JSONL 只包含 Anettrace 网络轨道；Running/Runnable/Sleeping 等线程状态必须来自系统 Perfetto。`--perfetto-events` 不能和 `--traffic` 或 `--capture-trace` 组合。

## 主机编排器

需要主机自动管理 Android Perfetto、Anettrace、simpleperf、外部命令、manifest 和完整性检查时：

```shell
python tools/capture_android_trace.py \
  --uid 10123 \
  --profile full \
  --simpleperf-app com.example.app \
  --trace-processor /path/to/trace_processor_shell \
  --out output/full-with-cpu
```

主机脚本的 profile 为 `sched`、`light`、`full`、`long`、`none`，默认 `sched`；它与设备端 `--trace-profile full|sched` 不是同一个参数集合。脚本要求用 `--uid` 或 `--pid` 限定范围，且 `--uid 0` 必须再加 `--pid`。输出目录必须是新的或空目录。

## 数据边界

所有 Perfetto 路径都不读取 packet payload。时间线会按功能保留地址、端口、协议、UID/TID、Socket/flow 标识和内核阶段等诊断元数据。分享 trace 前仍应把它视为可能包含网络拓扑和应用行为的敏感诊断文件。
