# 常见问题

先确认版本、公开参数与设备能力：

```sh
anettrace --version
anettrace -h
anettrace -t '?'
```

需要挂载详情时添加 `--debug` 或 `--libbpf-debug`，从第一条明确错误定位。

| 现象 | 检查与处理 |
| --- | --- |
| 参数组合被拒绝 | 参照 [CLI](CLI-Reference)；网络模式、直采、JSONL 有各自约束 |
| 无过滤或仅 UID 0 被拒绝 | 增加 UID/TID、协议或报文范围；`--force` 保留已有过滤条件 |
| BTF / probe 加载失败 | 检查 root、`/sys/kernel/btf/vmlinux`、目标探针及设备安全策略 |
| tracefs 不可用 | 检查 `/sys/kernel/tracing` 或 `/sys/kernel/debug/tracing` 的挂载与访问权限；独立 tracefs 受支持 |
| monitor 不可用 | 需要 BPF TRACING/fentry/fexit；检查内核能力及日志 |
| 没有目标应用事件 | 检查 UID、协议与端点方向；`--tid` / 旧 `--pid` 只匹配一个线程 |
| 流量过滤被拒绝 | traffic 仅支持协议、UID、TID；`--traffic-ui` 使用同样规则 |
| 交互流量变为追加表格 | 检查是否重定向或使用 `TERM=dumb` |
| `.pftrace` 未生成 | 检查 Perfetto、输出目录、空间和退出日志；环形模式用 Ctrl+C/SIGTERM 收尾 |
| 仅系统采集报权限错误 | 使用有系统 Perfetto 权限的 adb shell；ROM 也可能限制数据源 |
| 旧 Perfetto 提示未确认就绪 | 不支持 `--notify-fd` 时使用兼容模式；从进程启动计时 |
| 离线报告没有网络数据 | 输入应含 Anettrace 网络事件；仅系统 trace 不满足要求 |
| 离线环境无法启动分析 | 提前安装 Python 依赖，并提供 `--trace-processor /path/to/trace_processor_shell` |
| 报告按钮无法定位 Perfetto | 运行 `serve report --open`，确保原 trace SHA-256 一致并可访问 Perfetto UI |
| 调度覆盖未知 | 输入需有系统 sched 数据；未覆盖不能当作零或网络等待 |

旧 JSONL 可重新转换以更新展示，但新字段和探针证据需要重新采集。筛选报告只改变统计范围，不裁剪或脱敏原 trace。

TCP 诊断 ADB 中断时，用 manifest 中的 session ID 执行恢复，不扫描无关目录：

```sh
python3 tools/diagnose_android_connect.py \
  --recover-session 0123456789ab --recover-action inspect
```

后续 `pull` / `cleanup` 见 [[TCP 建连诊断|TCP-Connect-Diagnostics]]。反馈时提供版本、完整命令、系统/内核、第一条错误及相关日志；分享前检查 trace 和报告内的诊断信息。
