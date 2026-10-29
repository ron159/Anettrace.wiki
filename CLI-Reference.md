# CLI 完整参考

以下内容对应 `Anettrace 0.8.13` 正式版实际 `-h`。示例统一使用 `anettrace`；源码构建时可替换为 `./src/anettrace`，Android 上可替换为 `/data/local/tmp/anettrace`。

帮助页末尾还会显示版权、作者 `ron` 和项目地址 `https://github.com/ron159/Anettrace`；本页其余章节按当前公开参数及组合语义整理。

## 基本语法

```shell
anettrace [过滤条件] [分析或输出模式] [显示与高级选项]
```

多数终端追踪模式必须给出过滤条件。全量追踪会带来明显性能与数据范围风险，因此无过滤执行 `all` 会被拒绝；只有明确需要时才加 `--force`。

## 报文与归属过滤

| 参数 | 说明 | 示例/注意事项 |
| --- | --- | --- |
| `-s, --saddr ADDR` | 源 IPv4/IPv6 地址 | `--saddr 192.0.2.10` |
| `-d, --daddr ADDR` | 目标 IPv4/IPv6 地址 | `--daddr 2001:db8::10` |
| `--addr ADDR` | 源或目标地址 | 双向关注同一地址时更方便 |
| `-S, --sport PORT` | TCP/UDP 源端口 | `--sport 443` |
| `-D, --dport PORT` | TCP/UDP 目标端口 | `--dport 53` |
| `-P, --port PORT` | TCP/UDP 源或目标端口 | `--port 443` |
| `-p, --proto PROTO` | L3/L4 协议 | 常见值：`tcp`、`udp`、`icmp`、`arp` |
| `--netns INODE` | 网络命名空间 inode | 容器/多 netns 场景 |
| `--netns-current` | 当前进程所在网络命名空间 | 自动读取 `/proc/self/ns/net` |
| `--tid TID` / `--pid TID` | 精确线程 ID | 保留旧参数名，但语义是 TID，不是整个 TGID |
| `--uid UID` | 当前用户 ID | 支持 `--uid 0`；Perfetto 下仅 UID 0 仍过宽 |
| `--min-latency US` | skb 最短存活时间，微秒 | 仅支持带报文上下文的模式，并自动启用 latency 展示 |
| `--pkt-len LEN` | IP 包长度，含 IP header | 单值 `1200` 或范围 `1000-1500` |
| `--tcp-flags FLAGS` | TCP flags | 允许字符：`S`、`A`、`P`、`R` |

过滤通常按“同时满足”组合。例如只看 UID 10187 发往 443 的 TCP：

```shell
anettrace --uid 10187 --proto tcp --dport 443 --detail
```

## 分析模式

| 参数 | 作用 |
| --- | --- |
| `--traffic` | 按线程和 flow 展示 TCP/UDP 应用层收发字节；可与 `--capture-trace` 同时开启 |
| `--traffic-ui` | 交互流量界面，隐含 `--traffic`；提供速率、累计量、进程汇总和历史 |
| `--interval SEC` | 流量刷新间隔，默认 1 秒，范围 1–3600 |
| `--basic` | 基础模式，不维护 skb 完整生命周期 |
| `--diag` | 诊断模式，按规则识别异常路径 |
| `--diag-quiet` | 诊断模式只打印异常包 |
| `--diag-keep` | 发现异常后继续运行，不立即退出 |
| `--drop` | skb drop 监控模式，替代旧 droptrace 用法 |
| `--drop-stack` | 输出 `kfree_skb` 内核函数调用栈 |
| `--sock` | Socket 模式 |
| `--monitor` | 轻量监控模式；实际可用性取决于 BPF TRACING/fentry/fexit 与 BTF |
| `--rtt` | RTT 统计模式 |
| `--rtt-detail` | RTT 明细模式 |
| `--filter-srtt MS` | 按最小 first-acked RTT 过滤 |
| `--filter-minrtt MS` | 按最小 last-acked RTT 过滤 |
| `--latency-show` | 显示内核函数之间的延迟 |
| `--latency-free` | 将 skb free 纳入延迟统计 |
| `--latency` | 延迟模式 |
| `--latency-summary` | 输出延迟统计汇总，并启用 latency 模式 |

`--basic`、`--diag`、`--drop`、`--sock`、`--monitor`、`--rtt`、`--latency` 属于不同分析模式，一次运行不要选择多个。`--drop`/`--rtt` 也不能再指定自定义 `--trace`。

## Trace 抓取与导出

| 参数 | 作用 | 默认/约束 |
| --- | --- | --- |
| `-t, --trace TARGET` | 开启指定 trace 组或目标 | `-t '?'` 列出当前内核可用目标；`all` 开全部 |
| `--perfetto-events PATH` | 将网络事件写为 Perfetto 转换用 JSONL | 与直采、traffic 互斥；需要过滤或 `--force` |
| `--capture-trace` | 直接抓系统 Perfetto 与 Anettrace 网络事件 | 默认 10 秒、`full` profile；终端不打印逐条网络 trace |
| `--system-trace-only` | 仅系统 Perfetto，不加载 BPF | 必须配合直采；有 Perfetto 权限的 Android shell 无需 root |
| `--ring-buffer` | 持续运行，只保留停止前 `--duration` 秒 | 必须与 `--capture-trace` 一起使用 |
| `--trace-tags` | 极简网络标签，保留包参数与 socket 创建，隐藏箭头和重复概览 | 用于直采/JSONL；与 trace-detail、connect-diagnostics 互斥 |
| `--trace-detail` | 展开已注册且可挂载的内核网络阶段 | 仅用于直采或 JSONL 导出 |
| `--connect-diagnostics` | 收集受约束的 TCP connect 诊断证据 | 仅用于直采或 JSONL 导出 |
| `--wakeup-chain` | 记录网络调用入口的直接唤醒到运行上下文 | 用于直采/JSONL，需要调度 tracepoints |
| `--rx-context` | 同 skb 获得 socket 证据后补全早期 RX | 用于直采/JSONL，需要 UID，不能与 tid/pid 组合 |
| `--perfetto-config PATH` | 设备上的自定义 Perfetto textproto | 直采专用；与 trace-profile 互斥 |
| `--trace-profile PROFILE` | 系统 trace profile | 直采专用，仅 `full` 或 `sched` |
| `--duration SEC` | 抓取时长或环形保留窗口 | 仅用于直采或 JSONL 导出 |
| `--output PATH` | 合并后的 `.pftrace` 或已存在目录 | 仅用于直采；不会覆盖已有目标文件 |

默认网络展示为精简模式；`--trace-tags` 选极简，`--trace-detail` 选详细。`--trace-profile` 只选择系统数据源；`--detail` 增加字段，`--force` 放宽范围检查并保留已有过滤条件，均不改变网络粒度。

`--perfetto-config` 必须是可读、非空的普通文件，最多 4 MiB；配置顶层 `duration_ms` 被忽略，时长统一由 `--duration` 或环形模式管理。

`--system-trace-only` 仅接受系统采集、输出和通用选项，不接受 UID/TID、报文过滤、traffic、网络分析或 BPF 控制参数；可组合 `--ring-buffer`、`--trace-profile` 或 `--perfetto-config`。

关键组合规则：

| 组合 | 是否支持 | 说明 |
| --- | --- | --- |
| `--traffic --capture-trace` | 支持 | 前台显示流量，后台保存联合 trace |
| `--traffic --capture-trace --ring-buffer` | 支持 | Ctrl+C 后打印最后区间并保存尾部窗口 |
| `--traffic --perfetto-events` | 不支持 | 两条输出路径相互独立 |
| `--capture-trace --perfetto-events` | 不支持 | 一个是直采合并，一个是网络 JSONL |
| `--capture-trace --trace TARGET` | 不支持 | 文件抓取与终端逐事件 trace 需分两个进程 |
| `--output` 单独使用 | 不支持 | 必须配合 `--capture-trace` |
| `--ring-buffer` 单独使用 | 不支持 | 必须配合 `--capture-trace` |

## 事件显示

| 参数 | 作用 |
| --- | --- |
| `--date` | 显示本地日期和时间 |
| `--timestamp` | 显示原始 monotonic timestamp |
| `--id` | 以十六进制显示 IPv4 ID |
| `--mark` | 以十六进制显示 skb mark |
| `-c, --count N` | 普通模式在 N 个事件/报文后退出；traffic 模式在 N 次报告后退出 |
| `--hooks` | 若由 netfilter 丢弃，显示 netfilter hook |
| `--tiny-show` | 减少终端输出字段 |

`--date` 与 `--timestamp` 互斥。`--detail` 会同时启用 `--id` 和 `--mark`。

## 高级追踪控制

| 参数 | 作用 | 注意事项 |
| --- | --- | --- |
| `--force` | 放宽无过滤或宽泛 UID 0 的采集检查 | 保留已有过滤条件，不切换网络粒度 |
| `--ret` | 显示函数返回值 | 仅在对应 probe 有返回信息时有效 |
| `--detail` | 显示 PID、网卡等扩展报文信息 | 同时打开 ID 与 mark |
| `--trace-stack TARGET` | 为指定 trace/组打印调用栈 | 可用目标以 `-t '?'` 为准 |
| `--trace-matcher TARGET` | 指定可用于匹配报文的 trace | 仅支持带报文上下文的模式 |
| `--trace-exclude TARGET` | 排除 trace/组 | 用于缩小默认或显式集合 |
| `--trace-noclone` | 不追踪 skb clone | 减少 clone 相关事件 |
| `--trace-free TARGET` | 自定义 free 函数 | 仅支持带报文上下文的模式 |
| `--func-stats` | 只统计函数调用 | 不输出完整逐包时间线 |
| `--rate-limit N` | 将输出限制到每秒 N 条 | default timeline 与 diag 模式不支持 |
| `--btf-path PATH` | 指定 vmlinux BTF 文件 | 用于系统默认路径不可用的场景 |

## 日志与通用参数

| 参数 | 作用 |
| --- | --- |
| `-v` | 显示普通日志信息 |
| `--debug` | 显示 Anettrace debug 信息 |
| `--libbpf-debug` | 显示 libbpf debug 信息 |
| `--bpf-debug` | `--libbpf-debug` 的兼容别名 |
| `--bpf-program-debug` | 内核 BPF 调试信息，仅 `BPF_DEBUG` 构建提供 |
| `-h, --help` | 显示帮助 |
| `-V, --version` | 显示版本、commit、构建类型和平台 |

## 主机工具与离线分析

`tools/capture_android_trace.py` 支持 `--package` 解析 UID，或直接指定 `--uid` / `--tid`。`--package` 与 `--uid`、`--tid` 与旧 `--pid` 分别互斥；共享 UID 包含全部共享应用。主机 `--profile` 支持 `sched/light/full/long/none`，默认 `sched`。见 [[应用链路采集|Application-Flow-Capture]]。

离线报告的 `inspect/analyze/serve/validate` 及筛选参数由独立 Skill 提供，详见 [[离线报告|Network-Performance-Report]] 与 [[分析 Skill|Analysis-Skill]]。离线 `--pid` 是进程筛选，区别于采集器的历史参数。

## Traffic 模式的额外限制

`--traffic` 只支持 `--proto tcp|udp`、精确 TID 和 UID 过滤，不支持地址、端口、netns、包长、TCP flags、最小 skb 延迟，也不能与报文/Socket 分析模式组合。它需要 BTF 构建。详见 [[线程流量统计|Traffic-Statistics]]。
