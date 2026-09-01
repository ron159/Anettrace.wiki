# Anettrace 使用手册

Anettrace 是面向 Linux 与已 root Android 设备的 eBPF 网络诊断工具。它可以从内核中追踪报文、Socket 和网络函数，也可以统计线程流量、生成 Perfetto 时间线，并对 Android 应用的 TCP 主动建连进行根因分析。

> 本 Wiki 按 `v0.6.1`（commit `b0d70a8`）的正式版 `-h`、源码参数校验和主机工具编写。先在目标设备执行 `anettrace --version` 与 `anettrace -h`，确认二进制和文档版本一致。

## v0.6.1 更新

`v0.6.1` 是兼容性和诊断效率更新，原有命令用法保持不变：

- 修复 iptables 名称写入事件缓冲区时的大小与内核兼容问题；
- 缓存 `/proc/kallsyms` 查询结果，避免重复扫描内核符号；
- 保护较新内核上的 TCP timer 字段读取，减少字段缺失导致的 BPF 加载异常；
- `anettrace -h` 现在显示作者 `ron` 和项目 GitHub 地址。

完整发布说明见 [v0.6.1 Release Notes](https://github.com/ron159/Anettrace/blob/v0.6.1/docs/releases/v0.6.1.md)。

## 先按目标选择入口

| 目标 | 推荐入口 | 结果 |
| --- | --- | --- |
| 查看一个报文经过哪些内核函数 | `--proto/--addr/...` 加 `--detail` | 终端逐事件时间线 |
| 自动判断异常路径 | `--diag` | 终端诊断结论 |
| 定位内核丢包 | `--drop`，必要时加 `--drop-stack` | 丢包点、reason、可选调用栈 |
| 按线程查看 TCP/UDP 流量 | `--traffic` | 周期性流量表 |
| 抓系统调度与网络联合时间线 | `--capture-trace` | 可直接用 Perfetto UI 打开的 `.pftrace` |
| 持续抓取，只保留停止前 N 秒 | `--capture-trace --ring-buffer` | Ctrl+C 后保存尾部窗口 |
| 一边看流量一边后台抓 Trace | `--traffic --capture-trace` | 前台流量表和后台 `.pftrace` |
| 判断 Android 应用 TCP 连接为何失败 | `tools/diagnose_android_connect.py` | 诊断报告、JSON、Perfetto 时间线 |
| 与已有 Perfetto 工具链集成 | `--perfetto-events` | 网络 JSONL，主机侧转换和合并 |

## 最短可用示例

Linux 源码构建路径：

```shell
sudo ./src/anettrace --proto icmp --detail
```

Android 正式版二进制位于 `/data/local/tmp` 时：

```shell
adb shell su -c '/data/local/tmp/anettrace --traffic --proto tcp --uid 10187 --interval 2'
```

后台抓取并同时显示流量：

```shell
adb shell su -c '/data/local/tmp/anettrace \
  --traffic --capture-trace --ring-buffer \
  --duration 30 --interval 2 --proto tcp --uid 10187 \
  --output /data/local/tmp/browser-network.pftrace'
```

按 Ctrl+C 停止后拉取：

```shell
adb pull /data/local/tmp/browser-network.pftrace .
```

## 使用前必须知道

- Anettrace 需要 root、BPF program load/attach 权限，以及目标模式所需的内核能力。
- 默认 CO-RE 构建需要可读的 `/sys/kernel/btf/vmlinux`。构建成功不代表所有 Android vendor 内核都能挂载全部跟踪点。
- 不建议无过滤抓全机数据。常规追踪与 Perfetto 导出都会检查过滤条件；只有明确接受性能和数据范围时才使用 `--force`。
- `--pid` 保留历史命名，实际过滤的是精确线程 ID（TID）；应用级过滤通常优先使用 `--uid`。
- 网络时间线和 TCP 建连诊断不读取或保存 packet payload、URL、Header、SNI 或 DNS 内容，但会按功能保留地址、端口、UID/TID 等诊断元数据。

## 文档导航

- [[快速开始|Quick-Start]]：下载、部署、权限与第一个命令
- [[CLI 完整参考|CLI-Reference]]：当前 `-h` 的全部选项、默认值与组合规则
- [[报文追踪与分析模式|Packet-Tracing-and-Diagnostics]]
- [[线程流量统计|Traffic-Statistics]]
- [[Perfetto 抓取与环形缓冲|Perfetto-Trace-Capture]]
- [[Android TCP 建连诊断|TCP-Connect-Diagnostics]]
- [[编译与设备要求|Build-and-Device-Requirements]]
- [[常见问题与排障|Troubleshooting]]

## 版本与下载

- [Anettrace v0.6.1 Release](https://github.com/ron159/Anettrace/releases/tag/v0.6.1)
- [项目源码](https://github.com/ron159/Anettrace)
- [v0.6.1 对应源码](https://github.com/ron159/Anettrace/tree/v0.6.1)
