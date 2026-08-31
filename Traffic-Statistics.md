# 线程流量统计

`--traffic` 周期性打印 TCP/UDP 应用层收发字节，并按 PID、TID、进程名、协议、地址族和本地/远端端点分 flow 聚合。它既可单独运行，也可与 `--capture-trace` 同进程运行。

## 最小示例

```shell
# 每秒显示所有可归属的 TCP/UDP flow
sudo ./src/anettrace --traffic

# 每 2 秒显示 UID 1000 的 TCP flow
sudo ./src/anettrace --traffic --proto tcp --uid 1000 --interval 2

# 精确线程过滤；--pid 的语义是 TID
sudo ./src/anettrace --traffic --pid 24831 --interval 5
```

`--interval` 默认 1 秒，允许 1–3600 秒。

## 表格含义

| 列 | 含义 |
| --- | --- |
| `PID` | 线程组 ID（通常理解为进程 ID） |
| `TID` | 实际执行 send/recv 的线程 ID |
| `COMM` | 内核记录的线程名，最多显示 16 个字符 |
| `P` | `TCP` 或 `UDP` |
| `AF` | 地址族，`4` 或 `6` |
| `LADDR:PORT` | 本地地址与端口 |
| `RADDR:PORT` | 远端地址与端口 |
| `APP_TX_KB` | 该 flow 在当前报告窗口内累计成功发送的应用 payload |
| `APP_RX_KB` | 该 flow 在当前报告窗口内累计成功接收的应用 payload |

标题中的 `cumulative application payload per flow` 指当前报告区间内按 flow 累计；下一次报告会进入新的区间。若窗口内无数据，会显示 `(no traffic in this interval)`。

## 它统计什么

统计来自 TCP/UDP `sendmsg`/`recvmsg` 的成功返回值，表示可归属到线程和 flow 的应用 payload。它不等于 tcpdump/Wireshark 的链路层字节数，也不包含：

- 以太网、IP、TCP/UDP 协议头；
- SYN、ACK、FIN 等没有应用 payload 的控制包；
- TCP 重传带来的额外链路字节；
- 纯内核转发流量；
- 已到达内核但尚未被应用读取的数据；
- 失败或未完成系统调用没有成功返回的字节。

因此，适合回答“哪个线程成功读写了多少应用数据”，不适合替代网卡计数器或抓包工具计算线路总流量。

## 支持的过滤器

Traffic 专用通路只支持：

- `--proto tcp` 或 `--proto udp`；
- `--pid TID`；
- `--uid UID`。

地址、端口、netns、包长、TCP flags、最小 skb latency 都不支持。下面的命令会被明确拒绝：

```shell
anettrace --traffic --dport 443
anettrace --traffic --addr 192.0.2.10
```

如果只想看某个服务，优先使用 UID 或执行该网络 I/O 的精确 TID。需要地址/端口过滤时，应改用终端报文追踪或 Perfetto 抓取。

## 控制报告次数

```shell
# 每 2 秒报告一次，共 5 次后退出
sudo ./src/anettrace --traffic --interval 2 --count 5 --uid 1000
```

收到 Ctrl+C 时，程序会先打印最后一个尚未满 `--interval` 的区间，再清理 BPF 资源。若 map 容量不足，会打印 `traffic: ... samples dropped` 警告；此时表中数据不完整，应缩小 UID/TID/协议范围。

## 同时后台抓取 Perfetto

```shell
sudo ./src/anettrace \
  --traffic --capture-trace \
  --duration 20 --interval 2 \
  --proto tcp --uid 1000 \
  --output ./app-network.pftrace
```

组合模式下：

- 终端只显示流量表，不刷出逐条网络 trace；
- 网络事件和系统线程状态在后台写入 `.pftrace`；
- 非环形模式在 `--duration` 到期后保存；
- `--count` 表示流量报告次数，达到次数也会停止并保存 trace；
- Ctrl+C 会先打印最后区间，再停止 Perfetto 并生成文件。

持续运行并只保留停止前 30 秒：

```shell
sudo ./src/anettrace \
  --traffic --capture-trace --ring-buffer \
  --duration 30 --interval 2 \
  --proto tcp --uid 1000 \
  --output ./app-network-ring.pftrace
```

更多直采说明见 [[Perfetto 抓取与环形缓冲|Perfetto-Trace-Capture]]。

## 能力要求

Traffic 使用专用 BPF 程序并要求 BTF 构建。目标内核还必须允许挂载对应 TCP/UDP send/recv probes。若只缺少一侧 probe，程序会报 `TCP/UDP send/receive probes are incomplete`，不会输出看似正常但方向不完整的数据。
