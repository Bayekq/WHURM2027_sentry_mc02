# DM-MC02 可选采集与离线绘图

采集、绘图脚本及测试源自 [ttwards/mambo](https://github.com/ttwards/mambo/tree/master/skills/mambo)，本目录针对 LuojiaFox 增加了离线检查和示例端口保护。

下列命令从 `skills/LuojiaFox/` 执行。优先使用已有数据。当前工程未确认实现 AresPlot 服务端，普通 UART、USB CDC 和板间协议均不能直接接受该工具的命令。不要向 USART1、USART10 或未经核实的串口试发采集帧。

## 离线操作

Python 3.10 以上可直接检查 [示例配置](aresplot-capture-example.json)。检查不会打开串口，也不会创建 CSV。绘图另需 matplotlib。

```powershell
python scripts/aresplot_capture.py --config references/aresplot-capture-example.json --check-config
python -B -m unittest discover -s tests
```

CSV 需有 `timestamp_ms` 和至少一个数值列，`host_time_utc` 可选。以下示例选择自首个有效样本起 0 到 3 秒内的 `loop_time_us`。

```powershell
python scripts/render_aresplot_csv.py capture.csv --series loop_time_us --start 0 --end 3 --output loop.png
```

检查坏行、时间戳回绕或复位、丢帧和实际更新率。复位前后的点不能用于推断真实间隔。出现采样空洞先缩减通道或降低频率，保留同一区间的原始 CSV。

## 只有兼容调试固件才能实采

1. 核对固件支持 `SET_SAMPLE_RATE`、`START_MONITOR`、ACK、毫秒时间戳与 float32 数据帧，确认独占串口、电平、波特率和用户授权。虽然脚本不发送 `SET_VARIABLE`，采集仍会向目标发送采样率、地址和启停命令。
2. 复制示例为独立配置，参考 [JSON Schema](aresplot-capture-schema.json)。替换 `OFFLINE_EXAMPLE`、波特率、变量和输出路径。带 `OFFLINE_EXAMPLE` 标记的配置只供离线检查，不允许用 `--port` 覆盖。示例中的地址、变量名和速率仅用于离线测试。输出文件会被覆盖，选择新文件名。
3. 用 [当前角色的 ELF](environment.md) 和源码逐项核对变量名、地址、大小与类型。只观察生命周期稳定、自然对齐的全局或静态标量。排除栈地址、外设寄存器、执行器指令和整个结构体。每次重新链接后重新解析地址。脚本按 DM-MC02 的 DTCMRAM、RAM_D1、RAM_D2、RAM_D3 限制范围，`address_ranges` 只能收窄。通过地址检查不代表变量与固件匹配。
4. `sample_rate_hz`（1 至 1000）和 `sample_period_ms` 二选一，周期会转成整数 Hz。使用 `--check-config` 复查本地参数。有 pyserial 且上述条件满足后，使用审核过的配置，例如 `python scripts/aresplot_capture.py --config capture.json --trusted-debug-target`。从少量通道、短时间开始。脚本退出时会尝试发送零变量监控帧停止采集，若失败需核实目标状态。
