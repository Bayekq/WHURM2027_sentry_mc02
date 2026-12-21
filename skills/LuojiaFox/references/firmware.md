# 源码与数据流

下列路径相对 `RM2027-LFTemplate/`。分层路径以 `RM2027-LFCore/` 为起点。

## 找到生效的代码

- 从 `Core/Src/main.c` 看 MPU、缓存、外设、BSP 和调度器的初始化顺序。对照 `Core/Src/freertos.c` 的任务创建语句，查找 LFCore 中同名入口和生成文件中的弱定义。新增 C++ 任务或 HAL 回调时保留 C 链接，检查最终符号是否唯一。
- 应用流程放在 `4_Application/`，设备与协议放在 `2_Device/`，通用驱动、算法及计时放在 `1_Middleware/`。查看相邻实现和 `core_template.cpp/.hpp`，沿用工程的 C++14 和 `.clang-format`。保留 CubeMX 的用户代码区及已有手工改动，重新生成后检查差异。
- 共享状态见 `3_LuojiaFox/lf_core.cpp` 和 `lf_core.hpp`。任务通过 `LuojiaFox::system_state` 更新及读取快照。注意其任务临界区。中断里沿用对应驱动的缓存或通知机制，留给任务解析和发布。
- 角色配置表达预期能力。核对实际创建的任务、编译分支、初始化和中断入口后，再判断某个外设是否闲置。

## 双板通信

沿接收路径逐段找第一个不符合预期的位置。

1. 在 `Core/Src/usart.c` 核对 USART10，在 `stm32h7xx_it.c` 查串口及 DMA 中断转发。
2. 在 `2_Device/Communication/dvc_communication.cpp` 跟踪 `Communication::init`、`HAL_UARTEx_ReceiveToIdle_DMA`、接收回调、环形缓存和 `pollFrame`。对照 `communication_protocol.cpp/.hpp` 的帧编码、长度、校验和消息方向。
3. 在 `4_Application/Board_link/app_board_link.cpp` 查 `BoardLink_Task` 的初始化重试、轮询、发送及接收处理。对照同名头文件中的 `kProtocolVersion`、载荷布局和周期。当前版本为 2，轮询间隔 2 ms，发送间隔 10 ms。更改协议需核对两端结构尺寸、字段顺序、单位和版本。
4. 区分最近一次成功读取的数据与当前在线状态。`getRemoteChassisData` 和 `getRemoteGimbalData` 可返回历史快照，`isPeerOnline` 另查是否收到过数据以及包龄是否小于 `link_timeout_ms`，当前两端均为 200 ms。

例如“云台离线但底盘一直在发”，对照同一时间段两侧的发送尝试、忙丢弃、接收丢弃、无效帧和最后有效接收时间。发送成功计数无法证明对端验帧成功。先排查传输，再核对消息方向、版本、本机与对端 ID、长度和序号。

## BMI088 与姿态

- 从 `4_Application/INS/app_ins.cpp` 的 `INS_Task` 跟到 `2_Device/BMI088/dvc_bmi088.cpp`，确认初始化、采样、轴映射、滤波和发布路径。检查时间步与实际调度周期，分清 g、rad/s、°/s、弧度与角度。
- `INS_USE_MAHONY` 未被覆盖时默认为 0，走 `1_Middleware/Algorithm/Quatertion/alg_quaternion.cpp` 的 `quaternionEkfUpdate`。为 1 时才走 `Mahony/alg_mahony.c` 的 `Mahony_Init`、`Mahony_Update` 和 `Mahony_ComputeAngles`。查编译选项、预处理分支和最终 ELF，避免只凭文件存在判断算法生效。
- 若角度异常，先比较同一时刻的传感器输入、解算输出、快照和板间载荷。定位首次偏离的环节后再改单位、坐标变换或滤波参数。
