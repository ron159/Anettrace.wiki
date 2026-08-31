# 报文追踪与分析模式

Anettrace 的终端模式适合快速回答“包走到哪里”“在哪里被丢弃”“哪个阶段耗时”“Socket 或 RTT 是否异常”等问题。模式选择后，再用地址、端口、协议、TID、UID 等条件缩小范围。

## 默认报文生命周期

不指定分析模式时，Anettrace 使用默认 timeline，把同一 skb 的关键内核函数按时间关联：

```shell
sudo ./src/anettrace --proto tcp --dport 443 --detail
```

推荐至少设置一个过滤条件。默认/`all` 在没有过滤条件时会被拒绝，因为全机所有报文和跟踪点可能造成明显开销。`--force` 只应在你已经评估范围后使用。

常用过滤组合：

```shell
# 双向关注一个地址
sudo ./src/anettrace --addr 192.0.2.10 --detail

# 指定 UID 的 TCP 流量
sudo ./src/anettrace --uid 1000 --proto tcp --detail

# 指定精确线程；--pid 的实际语义是 TID
sudo ./src/anettrace --pid 24831 --proto udp --detail

# 只看 IP 长度在 1000–1500 字节的 TCP SYN/ACK
sudo ./src/anettrace --proto tcp --pkt-len 1000-1500 --tcp-flags SA
```

## Basic 模式

`--basic` 不维护 skb 的完整生命周期，适合只需要低复杂度事件输出的场景：

```shell
sudo ./src/anettrace --basic --proto udp --port 53 --detail
```

如果需要跨函数关联同一报文、显示函数间 latency 或运行诊断规则，应使用默认 timeline 或对应专用模式。

## Diag 异常诊断

`--diag` 使用项目内 `src/trace.yaml` 的诊断规则识别异常路径：

```shell
sudo ./src/anettrace --diag --addr 192.0.2.10
```

- `--diag-quiet`：隐藏正常包，只保留异常信息。
- `--diag-keep`：发现异常后继续，不立即退出。
- `--hooks`：若 netfilter 丢弃报文，显示相关 hook。

```shell
sudo ./src/anettrace --diag --diag-quiet --diag-keep \
  --proto tcp --dport 443 --hooks
```

`--rate-limit` 不适用于 default timeline/diag，因为限流会破坏用于关联和判断的事件完整性。

## Drop 丢包定位

```shell
sudo ./src/anettrace --drop
sudo ./src/anettrace --drop --drop-stack
```

`--drop` 监控 skb 释放；内核提供 drop reason 时会一并解析。`--drop-stack` 会增加调用栈采集与输出开销，先用普通 drop 模式确定范围，再按需开启。Drop 模式有固定跟踪集合，不能同时指定 `--trace`。

## Socket 与 Monitor

```shell
sudo ./src/anettrace --sock --uid 1000
sudo ./src/anettrace --monitor
```

- `--sock` 聚焦 Socket 相关路径。
- `--monitor` 使用轻量监控路径；需要 BPF TRACING、BPF trampoline 和目标函数 BTF 等能力。许多 Android vendor 内核只具备部分能力，失败时应查看 `--debug`/`--libbpf-debug` 并换用兼容的 KPROBE 路径。

## RTT

```shell
# RTT 统计
sudo ./src/anettrace --rtt --proto tcp

# RTT 明细
sudo ./src/anettrace --rtt-detail --proto tcp

# 只保留 first-acked RTT 至少 50 ms 的数据
sudo ./src/anettrace --rtt --filter-srtt 50
```

`--filter-srtt` 与 `--filter-minrtt` 的单位是毫秒，分别针对 first-acked 和 last-acked RTT。RTT 模式有固定 trace 集合，不要再组合 `--trace`。

## Latency

```shell
# 显示内核函数间延迟
sudo ./src/anettrace --latency --proto tcp --latency-show

# 输出延迟汇总
sudo ./src/anettrace --latency-summary --proto tcp

# 只关注 skb 存活至少 5000 微秒的路径
sudo ./src/anettrace --proto tcp --min-latency 5000
```

- `--latency-free` 把 skb free 纳入统计。
- `--min-latency` 单位为微秒，只能用于带报文上下文的模式，并自动打开 latency 展示。

## 自定义 trace 组和目标

先让目标设备列出实际可用目标：

```shell
sudo ./src/anettrace -t '?'
```

源码配置中的主要组包括 `link`、`packet`、`netfilter`、`ip`、`tcp`、`udp`、`icmp`、`socket` 和 `life`，但最终是否可挂载由目标内核决定。

```shell
# 只跟踪 TCP 组
sudo ./src/anettrace --trace tcp --uid 1000

# 开启所有目标，仍使用过滤器控制范围
sudo ./src/anettrace --trace all --addr 192.0.2.10

# 从集合中排除某个组/目标
sudo ./src/anettrace --trace all --trace-exclude netfilter --proto tcp

# 为指定目标采集调用栈
sudo ./src/anettrace --trace tcp --trace-stack tcp --uid 1000
```

`--trace-matcher`、`--trace-free` 等高级选项依赖报文上下文；若当前模式不支持，程序会直接拒绝，而不是静默忽略。

## 时间和输出字段

```shell
# 人类可读的本地时间
sudo ./src/anettrace --proto tcp --date --detail

# 原始 monotonic 时间戳，便于和其他内核数据对齐
sudo ./src/anettrace --proto tcp --timestamp --detail
```

`--date` 和 `--timestamp` 不能同时使用。`--detail` 会显示 PID、网卡等扩展信息，并自动启用十六进制 IPv4 ID 与 skb mark。只想缩短终端行时可使用 `--tiny-show`。
