# DM-MC02 接口表

仅适用本工程的 STM32H723VG。核对 `LuojiaFox_H7_Template.ioc` 中的 `Mcu.Name=STM32H723VGTx`、`ProjectManager.ProjectName` 和各引脚的 `.Signal`。再读 `Core/Src/` 对应外设的初始化与 MSP 配置，检查 `main.c` 是否调用。下表按 MCU 方向记录，不能直接当作插座针序。

| 接口 | MCU 信号 | 工程配置与用途 |
| --- | --- | --- |
| SWD | PA13 SWDIO，PA14 SWCLK | 调试接口，核对探针型号、序列号、参考电压和供电方向 |
| USART10 | PE3 TX，PE2 RX | 115200 8N1，双板通信，RX 循环 DMA、TX 普通 DMA |
| USART1 | PA9 TX，PA10 RX | 115200 8N1，裁判系统，入口见 `app_referee.cpp` |
| UART5 | PC12 TX，PD2 RX | 100000，HAL 9 位字长含偶校验、2 停止位，遥控接收见 `remote_control.cpp` |
| UART7 | PE8 TX，PE7 RX | 921600 8N1，查实际占用、插座和板上电路后再判断能否使用 |
| USART2 | PD5 TX，PD6 RX，PD4 DE | 10000000，RS-485 模式 |
| USART3 | PD8 TX，PD9 RX，PB14 DE | 10000000，RS-485 模式 |
| FDCAN1 / 2 / 3 | RX/TX 分别为 PD0/PD1、PB5/PB6、PD12/PD13 | 查 `fdcan.c`、总线分配和过滤器，区分 MCU 引脚与收发器总线侧 |
| SPI2 | PB13 SCK，PC1 MOSI，PC2_C MISO | 查 `spi.c` 及 BMI088 的片选和读写时序 |
| USB OTG HS | PA11 DM，PA12 DP | 查 `USB_DEVICE/` 与 USB 任务，确认 CDC 的业务协议 |

## 实物核对

查 [DM-MC02 V1.1 使用说明书](dm-mc02-manual-v1.1.pdf) 的 PDF 第 8、9 页（印刷页 6、7）和第 17 页（印刷页 15，整板管脚图）。注意手册中有几处标注冲突。

- SWD 的 P1 原理图与表格一致，1 为 VCC 3.3 V，2 为 GND，3 为 SWCLK，4 为 SWDIO。根据图中定位方向和实物核对 1 脚。
- UART7、UART10 的表格只列三脚，但 P13、P15 原理图及整板图画出四脚并带 5 V。USART1 的表格和 P10 图的针号也有差异。不要照搬三脚表或仅按线色接线。先核对实板丝印、插座方向和对应版本原理图，排除电源脚。
- SBUS 表格写 PC02，反相电路图和整板图标为 PD02，工程配置为 PD2 的 UART5_RX。排查遥控接收时检查反相电路与接口版本。

从仓库根目录的 `CtrBoard-H7_V1.0-管脚标注图240127.pdf` 和 `CtrBoard-H7_V1.0-240124.pdf` 查接口位置、网络名和供电，先核对实物版本与图纸是否一致。芯片复用功能可查 `STM32H723-Data_Sheet.pdf`。图纸与实物有冲突时先查清版本。

按信号名核对两端，确认接口电气标准、电平、地线、插座朝向及电源脚。仅对兼容的单端 UART 核对 TX 与对端 RX、RX 与对端 TX 及共地。勿用串口适配器电源脚给板子供电，勿把 RS-485 或 CAN 总线当 TTL 串口。SWD 参考电压脚的方向以探针文档为准，不能假设探针自带串口桥。
