# 常见问题与排障

先记录版本和能力，再看第一个明确错误：

```shell
anettrace --version
anettrace -h
anettrace -t '?'
```

需要加载/挂载细节时逐级增加：

```shell
anettrace ... -v
anettrace ... --debug
anettrace ... --libbpf-debug
```

`--bpf-debug` 是 `--libbpf-debug` 的兼容别名。

## 参数组合错误

| 错误或现象 | 原因 | 处理 |
| --- | --- | --- |
| `--date and --timestamp cannot be used together` | 两种时间显示模式互斥 | 只保留一个 |
| `multi-mode specified!` | 一次选了多个分析模式 | 在 basic/diag/drop/sock/monitor/rtt/latency 中只留一个 |
| `--traffic cannot be combined with --perfetto-events` | Traffic 与 JSONL 导出是独立输出路径 | 改用 traffic+capture，或分两个进程 |
| `--capture-trace and --perfetto-events are separate output modes` | 同时选了直采与 JSONL | 二选一 |
| `--capture-trace and --trace are standalone` | 文件抓取与终端逐事件 trace 互斥 | 启动两个进程，各自使用合适过滤 |
| `--output requires --capture-trace` | `--output` 是直采输出参数 | 加 `--capture-trace`，JSONL 直接把路径传给 `--perfetto-events` |
| `--ring-buffer requires --capture-trace` | 环形缓冲只适用于直采 | 加 `--capture-trace` |
| `--duration requires --capture-trace or --perfetto-events` | 普通终端追踪不使用 duration | 用 Ctrl+C/`--count`，或选择文件输出模式 |
| `--trace-profile requires --capture-trace` | 系统 profile 只属于直采 | 加 `--capture-trace` |
| `--trace-profile must be full or sched` | 设备端只支持两个 profile | 用 `full` 或 `sched` |
| `--trace-detail requires ...` | 该选项只调整时间线网络粒度 | 配合 capture 或 perfetto-events |

## 被拒绝的全量追踪

错误：

```text
don't allow to trace 'all' without any filter condition
```

这是性能保护，不是加载失败。优先添加 UID、精确 TID、地址、端口、协议或其他目标过滤：

```shell
anettrace --trace all --uid 10187 --proto tcp
```

只有确实需要全机数据并能承受开销时才使用 `--force`。

Perfetto 还会出现：

```text
--perfetto-events requires --uid, --pid, a packet filter, or --force
--uid 0 is too broad for Perfetto capture; add --pid, a packet filter, or --force
```

Root UID 往往覆盖大量系统流量，应再加 TID 或报文条件。

## Traffic 报错

| 错误 | 处理 |
| --- | --- |
| `--interval must be between 1 and 3600 seconds` | 调整刷新间隔 |
| `--traffic supports only --proto tcp or --proto udp` | 删除 L3 协议或改为 tcp/udp |
| `--traffic currently supports protocol, TID and UID filters only` | 删除地址、端口、netns、长度、flag、latency 过滤；改用 UID/TID |
| `--traffic cannot be combined with packet or socket trace modes` | 删除 diag/drop/sock/monitor/rtt/latency/终端 trace 等模式 |
| `--traffic requires a BTF build` | 使用 BTF/dual 构建并确认 `/sys/kernel/btf/vmlinux` 可读 |
| `TCP/UDP send/receive probes are incomplete` | 目标内核缺少或禁止必要 probe；查看 debug 日志，不能把结果当作完整流量 |
| `traffic: ... samples dropped` | map 容量不足；缩小 UID/TID/协议范围 |

## `debugfs is not mounted`

Linux 常见处理：

```shell
sudo mount -t debugfs debugfs /sys/kernel/debug
```

Android 上不要盲目修改系统挂载。先用 `mount` 检查 debugfs/tracefs，再确认 root namespace、SELinux 和 vendor 策略；设备策略不允许时，需要修改测试环境或内核配置，而不是反复重试同一命令。

## BTF 或 probe 挂载失败

依次检查：

```shell
ls -l /sys/kernel/btf/vmlinux
zcat /proc/config.gz | grep -E 'CONFIG_(BPF|BTF|KPROBE|FTRACE)'
anettrace -t '?'
```

部分 Android 设备没有 `/proc/config.gz`。`--monitor` 需要更完整的 BPF TRACING/fentry/fexit 能力；默认兼容路径可能仍可工作。使用 `--libbpf-debug` 找到第一个失败的 program/attach 点，再判断是缺少 BTF 类型、函数不可追踪、SELinux 拒绝还是内核配置缺失。

## 没有事件

1. 确认过滤方向、地址、端口、协议是否与实际流量一致。
2. 确认 `--pid` 给的是实际执行网络 I/O 的 TID；应用可能由其他线程发送。
3. 确认 Android UID 正确，shared UID 场景可能包含多个包。
4. 在另一个终端主动生成可控流量。
5. 用 `-t '?'` 确认目标内核存在相关 trace。
6. 临时缩小复杂度：先只保留 `--proto` 或 `--uid`，确认基本链路后再叠加过滤。

不要一开始就用 `--force` 全量抓取来“碰运气”；这会增加开销，也让结果更难分析。

## `.pftrace` 没有生成

- 确认设备存在并可执行 `/system/bin/perfetto`。
- 确认 `--output` 目标文件原先不存在，或目标是已存在目录。
- 环形模式必须用 Ctrl+C 或 SIGTERM 正常结束；SIGKILL 无法保证收尾。
- 查看设备剩余空间和进程日志。
- 若网络环提示提前覆盖，增加过滤或关闭 `--trace-detail`。
- 若已有 Perfetto/tracefs 会话占用资源，先让其所有者正常结束；TCP 诊断工具不会替你停止它。

## ADB 在 TCP 诊断中断开

不要手工扫描或删除所有临时目录。使用 invalid manifest 中的 12 位 session ID：

```shell
python3 tools/diagnose_android_connect.py \
  --recover-session 0123456789ab --recover-action inspect
```

然后按需执行 `pull --out ...` 或 `cleanup`。完整命令见 [[Android TCP 建连诊断|TCP-Connect-Diagnostics]]。

## 提交问题时建议附带

- `anettrace --version`；
- 使用的完整命令（先移除敏感地址/路径）；
- Android/Linux、内核版本和架构；
- BTF、debugfs/tracefs、Perfetto 是否可用；
- 从第一条明确错误开始的 `--debug`/`--libbpf-debug` 日志；
- 是否使用 Release 原始二进制，及其 SHA-256；
- 对 `.pftrace`、诊断报告和地址/UID/TID 信息完成隐私审查后，再决定是否上传。
