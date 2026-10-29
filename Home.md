# Anettrace 使用手册

Anettrace 面向 Linux 与 Android，提供 eBPF 报文/Socket 追踪、线程流量、Perfetto 联合采集、离线性能报告及 Android TCP 建连诊断。

采集器说明对应 **v0.8.13**；主机分析能力随 `master` 中的独立 Skill 更新。设备命令以 `anettrace --version`、`anettrace -h` 和 `anettrace -t '?'` 为准。

## 按任务选择入口

| 目标 | 入口 | 输出 |
| --- | --- | --- |
| 安装、部署与首次追踪 | [快速开始](Quick-Start) | Android 二进制或 Linux 源码构建 |
| 追踪报文、丢包、RTT 与延迟 | [报文追踪与诊断](Packet-Tracing-and-Diagnostics) | 终端事件与诊断 |
| 查看线程/进程速率、累计量与历史 | [流量统计](Traffic-Statistics) | `--traffic` / `--traffic-ui` |
| 网络与系统联合采集、环形抓取、仅系统采集 | [Perfetto 采集](Perfetto-Trace-Capture) | `.pftrace` 或 JSONL |
| 按包名抓取、查看唤醒与早期 RX | [应用链路采集](Application-Flow-Capture) | UID 范围内的链路与上下文 |
| 关联 socket / flow / packet / call | [Perfetto 链路分析](Perfetto-Chain-Analysis) | 原始事件、关联 ID 与 SQL |
| 分析已有轨迹，筛选连接与慢调用 | [离线收发性能报告](Network-Performance-Report) | HTML / JSON 与 Perfetto 定位 |
| 让 AI 分析轨迹，独立更新分析工具 | [独立分析 Skill](Analysis-Skill) | 可单独安装的 `anettrace-analysis` |
| 诊断 Android TCP 主动建连 | [TCP 建连诊断](TCP-Connect-Diagnostics) | 结论、证据及报告包 |

## 运行前提

网络追踪需要 root、BPF 权限及对应内核探针；默认 CO-RE 构建需要 BTF。Android `--capture-trace --system-trace-only` 可在有系统 Perfetto 权限的 `adb shell` 下运行，无需 root。主机离线分析无需设备。

`--tid`（旧 `--pid`）是精确线程过滤；应用范围可由主机 `--package` 解析 UID。时间线和报告保留地址、端口及线程等诊断信息。

## 参考

- [CLI 完整参考](CLI-Reference)
- [编译与设备要求](Build-and-Device-Requirements)
- [常见问题](Troubleshooting)
- [下载正式版](https://github.com/ron159/Anettrace/releases/latest)
- [源码与仓库文档](https://github.com/ron159/Anettrace)
