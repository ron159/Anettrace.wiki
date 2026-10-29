# 线程流量统计

`--traffic` 保留逐周期追加表格；`--traffic-ui` 提供实时速率、累计量、进程汇总和历史回看，隐含 `--traffic`。两者统计和过滤口径一致。

## 使用

```sh
# 交互界面：每秒刷新 UID 10187 的 TCP 流量
sudo ./src/anettrace --traffic-ui --proto tcp --uid 10187 --interval 1

# 逐周期表格：每 2 秒报告一次，共 5 次
sudo ./src/anettrace --traffic --uid 1000 --interval 2 --count 5

# 精确线程；兼容旧 --pid
sudo ./src/anettrace --traffic-ui --tid 24831
```

支持 TCP/UDP、UID、精确 TID；地址、端口、netns、包长等报文过滤不用于此模式。`--interval` 默认 1 秒，范围 1–3600 秒；`--count` 表示报告次数。

## 交互操作

| 按键 | 操作 |
| --- | --- |
| `p` / `f` | 进程汇总 / 线程与端点明细 |
| `j` / `k` | 下移 / 上移列表，或查看较新 / 较早历史 |
| `h` | 查看列表顶部记录最近 60 次采样，再按一次返回 |
| `q` / Ctrl+C | 停止；联合采集时保存 trace |

界面适配窄屏，IPv6 端点换行显示；列表按当前速率排序，保留已观察到的空闲记录和累计量。历史保留最近 60 次采样，时间跨度取决于 `--interval`。输出重定向或 `TERM=dumb` 时使用原有追加表格。

交互界面区分 `/s` 当前速率与本次累计，使用 B/KiB/MiB/GiB。旧表格只列出本周期活跃的 flow，`APP_TX_KB/APP_RX_KB` 是该内核记录的累计成功收发量（除以 1024），不是本周期增量；记录被淘汰或清理后可能重新累计。PID 是进程 ID，TID 是执行 I/O 的线程，内核线程名最多 15 字节。

## 同时抓取 Perfetto

```sh
./anettrace --traffic-ui --capture-trace --ring-buffer \
  --duration 30 --interval 1 --proto tcp --uid 10187 \
  --output /data/local/tmp/app-network.pftrace
```

Ctrl+C 正常结束并保存停止前窗口。不加 `--ring-buffer` 时，`--duration` 到期或达到 `--count` 后停止。详见 [[Perfetto 采集|Perfetto-Trace-Capture]]。

## 统计口径

统计成功 TCP/UDP sendmsg/recvmsg 返回的字节，包含 TLS 记录和应用层协议开销，`MSG_PEEK` 重复读取也计入；不代表网卡线上流量或运营商计费量。收发由不同线程执行时分别归属各自的 TID。UDP 端点不明时保留字节并显示未知。

总累计使用独立计数器；进程身份包含启动时间，避免 PID 复用。交互缓存最多保留 4096 个进程实例、16384 个线程/端点身份及各 60 次采样。达到容量、采样失败或内核记录丢失时会提示不完整；未知历史不当作零，明细之和不保证等于总量。

需要 BTF 构建及完整的收发 probes。完整界面和容量说明见[仓库文档](https://github.com/ron159/Anettrace/blob/master/docs/traffic-overview-experiment.md)。
