# Android TCP 建连诊断

TCP 建连诊断面向“应用调用 `connect()` 后为什么失败、超时或被拒绝”的问题。推荐从主机运行 `tools/diagnose_android_connect.py`：它会做能力预检、解析包名到 UID、启动有界抓取、关联 Socket 和内核证据，并生成可读报告与 Perfetto 时间线。

目标范围为 Android 15 及以上，但是否可用最终取决于 root、BTF、tracefs、Perfetto、tracepoint 和 attach backend 的实时预检，不只取决于 Android 版本。

## 准备

需要：

- 与当前源码 commit 匹配的 Android arm64 dual 二进制；
- 项目主机工具及 `tools/requirements-perfetto.txt`；
- 与工具兼容的 `trace_processor_shell`；
- 已连接且允许 root shell 的目标设备；
- 一个新的或空的本地输出目录。

正式版资产见 [v0.8.13 Release](https://github.com/ron159/Anettrace/releases/tag/v0.8.13)。脚本不会在运行时下载二进制或 Trace Processor。

创建独立 Python 环境：

```shell
python3 -m venv /tmp/anettrace-connect-venv
/tmp/anettrace-connect-venv/bin/pip install -r tools/requirements-perfetto.txt
```

## 运行一次诊断

```shell
/tmp/anettrace-connect-venv/bin/python tools/diagnose_android_connect.py \
  --package com.example.app \
  --binary /path/to/anettrace-0.8.13-android-arm64-dual \
  --trace-processor /path/to/trace_processor_shell \
  --out output/connect-report
```

默认最长 120 秒、报告预算 512 MiB、系统 profile 为 `sched`。若问题需要更广系统上下文可加 `--profile full`；可用 `--duration` 和 `--max-report-mib` 显式收紧边界。

如果 adbd 不是 root，只能显式传入你已经验证可信的包装前缀：

```shell
... --root-command 'su -c'
```

工具不会自动运行 `adb root`、`su` 或 Magisk，也不会停止、附着或修改另一个正在运行的 Perfetto/tracefs 会话。发现资源冲突时预检会失败。

可以把触发问题的主机命令放在最后：

```shell
... --out output/connect-report \
  --external-command adb shell am start -n com.example.app/.MainActivity
```

`--external-command` 必须是最后一个选项，其后的内容全部属于外部命令。

## 报告结论

每次 outbound TCP connect attempt 只会得到一个 outcome：

| Outcome | 含义 |
| --- | --- |
| `success` | 建连完成 |
| `local_rejection` | errno 映射为本地参数、资源或策略拒绝 |
| `network_unreachable` | errno 映射为网络、路由或主机不可达 |
| `peer_refused` | 观察到 `ECONNREFUSED`，或连接阶段有可靠关联的 reset |
| `timeout_no_response` | 直接观察到 `ETIMEDOUT`；SYN/重传只作为支持证据 |
| `kernel_drop` | SYN 生命周期中的内核 drop 被精确关联 |
| `interrupted_or_cancelled` | 直接错误或已证明的 close/进程退出取消 pending attempt |
| `incomplete_or_unknown` | 抓取结束仍 pending、errno 未知或证据不足 |

证据强度为 `direct`、`correlated` 或 `insufficient`。重传、RTT、调度等待等可以支持结论，但没有必要的直接/关联证据时不会被自动提升为根因。工具也不会用隐藏 latency 阈值把某个阶段武断标为“慢”。

报告状态：

- `valid`：核心能力和完整性要求满足；
- `degraded`：缺少可选证据，结论会注明限制；
- `invalid`：核心 probe 或事件完整性不满足，不给出根因判定。

## 输出目录

| 文件 | 内容 |
| --- | --- |
| `report.md` | 人类可读 verdict、证据和 Perfetto 下钻提示 |
| `report.json` | `anettrace.connect-diagnostics.v1` 机器接口 |
| `manifest.json` | 版本、能力、过滤、隐私标志和完整性信息 |
| `trace.pftrace` | 同一会话的证据时间线 |
| `session.log` | 已脱敏的编排与失败日志 |
| `SHA256SUMS` | 稳定报告文件的哈希 |

输出目录权限为 `0700`，文件为 `0600`。即使会话 invalid，也会保留脱敏 manifest 和日志用于排障，但不会伪造根因。

## 隐私边界

默认报告会保留诊断需要的 UID/TID、匿名应用与 Socket ID、地址、端口、协议、接口/netns、monotonic 时间、errno 和能力信息。它默认不持久化：

- 包名和 shared-UID 候选；
- 设备序列号、fingerprint、账户数据或完整应用列表；
- payload、URL、Header、SNI、DNS 查询名或响应内容；
- TLS 明文。

只有显式添加 `--include-package` 才会在当前报告写入目标包名和 shared-UID 候选。即便默认脱敏，地址、端口和时序仍可能敏感，分享前应审查报告和 trace。

## ADB 中断后的恢复

若抓取中断，invalid manifest 会保留非敏感的 12 位十六进制 session ID。设备重连后只针对该 session 操作：

```shell
# 查看是否仍有设备端文件
python3 tools/diagnose_android_connect.py \
  --recover-session 0123456789ab --recover-action inspect

# 拉取该 session
python3 tools/diagnose_android_connect.py \
  --recover-session 0123456789ab --recover-action pull \
  --out /path/to/recovery

# 明确清理该 session
python3 tools/diagnose_android_connect.py \
  --recover-session 0123456789ab --recover-action cleanup
```

恢复逻辑不会扫描无关目录，也不会把 ADB device selector 写进报告。

## 当前非目标

v1 不诊断 DNS/加密 DNS、QUIC/HTTP3、TCP 建连后的 HTTP/RPC 请求耗时，不抓 payload/TLS 明文，也不是常驻 flight recorder。报告 JSON 的规范接口位于 `schemas/connect-diagnostics-v1.schema.json`。
