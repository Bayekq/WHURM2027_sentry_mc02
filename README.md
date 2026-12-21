# WHURM2027_sentry_mc02

武汉大学 RoboMaster 哨兵的 [RM2027-LFTemplate](RM2027-LFTemplate) 固件工程。
底盘和云台各用一块 DM-MC02（STM32H723VG），共用一套源码，按角色分别编译。
工程使用 STM32 HAL、FreeRTOS、GNU C11 和 GNU C++14。

[构建固件](#构建固件) · [链接 Codex 技能](#链接-codex-技能) · [源码导航](#源码导航) · [开发与验证](#开发与验证)

## 构建固件

准备 GNU Arm Embedded 工具链、GNU Make 和 POSIX shell。Windows 下可用 MSYS2，
确保运行命令的终端能找到 `make`、`sh`、`arm-none-eabi-gcc` 和 `arm-none-eabi-g++`。
以下命令均从仓库根目录执行。

```sh
make -C RM2027-LFTemplate board-chassis -j4
make -C RM2027-LFTemplate board-gimbal -j4
```

只改一块板的应用时，运行对应的一行即可。修改共享代码或板间协议后，依次运行两行。
[Makefile](RM2027-LFTemplate/Makefile) 要求指定角色，不能在同一次调用中同时指定两个目标。

| 固件 | `BOARD_ROLE` | 本机 ID → 对端 ID | 遥控输入 | 工程内产物目录 |
| --- | --- | --- | --- | --- |
| [底盘](RM2027-LFTemplate/RM2027-LFCore/3_LuojiaFox/Board_cfg/board_cfg_chassis.hpp) | 1 | 9 → 10 | 直连接收机 | `build/board_chassis/` |
| [云台](RM2027-LFTemplate/RM2027-LFCore/3_LuojiaFox/Board_cfg/board_cfg_gimbal.hpp) | 2 | 10 → 9 | 板间转发 | `build/board_gimbal/` |

**调试时选对应角色目录里的 ELF。** 两个目录都生成 `LuojiaFox_H7_Template` 的
`.elf`、`.hex`、`.bin` 和 `.map` 文件。[Core.mk](RM2027-LFTemplate/Core.mk)
还会把最后一次成功构建的 ELF 复制到 `build/LuojiaFox_H7_Template.elf`。
按上面的顺序执行后，共享 ELF 对应云台。要保留原调试文件，可用 [独立构建命令](AGENTS.md#按改动验证)。

构建命令只生成文件。上板前核对角色、镜像、探针序列号和动力电状态。
接线时先看 [DM-MC02 接口表](skills/LuojiaFox/references/dm-mc02-wiring.md)，
手册中部分串口的引脚表与原理图有差异。

## 链接 Codex 技能

[LuojiaFox](skills/LuojiaFox/SKILL.md) 帮助定位固件代码、核对双板配置、分析姿态与通信问题。
使用 Codex 的队员可把整个 `skills/LuojiaFox` 目录链接到[个人技能目录](https://developers.openai.com/codex/skills/)。
这样更新仓库后，技能说明、脚本和参考资料也会一起更新。编译固件无需安装技能。

在**运行 Codex 的环境**中选一种方式执行。若目标已存在，先检查它指向哪份工作区，避免覆盖已有技能。

### Windows PowerShell

本地磁盘使用目录联接（Junction）。最后一行应显示仓库内的技能目录。

```powershell
$source = (Resolve-Path -LiteralPath '.\skills\LuojiaFox' -ErrorAction Stop).Path
$skillsDir = Join-Path $HOME '.agents\skills'
$link = Join-Path $skillsDir 'luojiafox'

New-Item -ItemType Directory -Path $skillsDir -Force | Out-Null
if (-not (Test-Path -LiteralPath $link)) {
    New-Item -ItemType Junction -Path $link -Target $source -ErrorAction Stop | Out-Null
}
Get-Item -LiteralPath $link | Select-Object FullName, LinkType, Target
```

### Linux、macOS 或 WSL

在 WSL 内运行 Codex 时，使用该 Linux 用户的主目录。

```sh
source_dir="$PWD/skills/LuojiaFox"
skills_dir="$HOME/.agents/skills"
link="$skills_dir/luojiafox"

if [ -f "$source_dir/SKILL.md" ]; then
    mkdir -p "$skills_dir"
    if [ ! -e "$link" ] && [ ! -L "$link" ]; then
        ln -s "$source_dir" "$link"
    fi
    ls -ld "$link"
else
    echo "请在仓库根目录执行" >&2
fi
```

### 验证与使用

在本仓库打开 Codex CLI 或 IDE 扩展，输入 `/skills` 或键入 `$`，查找 `luojiafox`。
目录名是 `LuojiaFox`，调用名取自 `SKILL.md` 的 `name` 字段。可在 Codex 对话中试用以下提示。

```text
$luojiafox 检查两块板的 ID、串口和超时配置，解释云台如何判断底盘在线。只读源码，不连接硬件。
```

默认用中文逐步解释。说“专家模式”可切换为精简诊断，说“新手模式”可切回。
两种模式都遵守 [硬件操作边界](AGENTS.md#硬件操作边界)。
如果技能未出现，先检查链接下能否读取 `SKILL.md`，再重启 Codex。移动仓库后需要核对链接目标。

## 源码导航

从 [main.c](RM2027-LFTemplate/Core/Src/main.c) 查看外设初始化顺序，
从 [freertos.c](RM2027-LFTemplate/Core/Src/freertos.c) 查任务入口和优先级。
业务源码集中在 [RM2027-LFCore](RM2027-LFTemplate/RM2027-LFCore)。

| 要查什么 | 从哪里开始 |
| --- | --- |
| 引脚、时钟、DMA 与外设初始化 | [CubeMX 配置](RM2027-LFTemplate/LuojiaFox_H7_Template.ioc)、[Core/Src](RM2027-LFTemplate/Core/Src) |
| 驱动、算法、DWT 周期统计 | [1_Middleware](RM2027-LFTemplate/RM2027-LFCore/1_Middleware) |
| BMI088、遥控器、电机、裁判系统与通信协议 | [2_Device](RM2027-LFTemplate/RM2027-LFCore/2_Device) |
| 角色配置、共享状态、设备检测、安全状态机与 C/C++ 接口 | [3_LuojiaFox](RM2027-LFTemplate/RM2027-LFCore/3_LuojiaFox) |
| 姿态、底盘、云台、板间通信、超级电容与 USB 任务 | [4_Application](RM2027-LFTemplate/RM2027-LFCore/4_Application) |

### 板间通信

[BoardLink_Task](RM2027-LFTemplate/RM2027-LFCore/4_Application/Board_link/app_board_link.cpp)
通过 USART10（115200、8N1）交换状态。[协议头文件](RM2027-LFTemplate/RM2027-LFCore/4_Application/Board_link/app_board_link.hpp)
定义载荷版本、2 ms 轮询间隔与 10 ms 发送间隔。两端当前都以 200 ms 为超时阈值。

**能读到上次的快照，不代表对端仍在线。** 判断在线状态要检查 `isPeerOnline(now_ms)`。
收到过有效数据且包龄小于超时阈值时，才算在线。排查丢帧时按
[串口接收、协议解析、应用验帧](skills/LuojiaFox/references/firmware.md) 的顺序检查，
避免向 USART10 插入日志。

### 底盘安全与速度规划

- **安全状态机**：汇总 `Detect`、轮电机故障码、温度、CAN Bus-off、裁判、超电和双板链路，
  统一产生底盘输出许可与降级比例。状态、恢复策略和调试方法见
  [安全与故障状态机](RM2027-LFTemplate/RM2027-LFCore/3_LuojiaFox/Safety/README.md)。
- **速度规划**：在 PID 前限制底盘线速度、角速度、加速度和 Jerk，并输出规划加速度供调试和
  后续前馈使用。参数、接入和实车标定方法见
  [底盘速度规划](RM2027-LFTemplate/RM2027-LFCore/4_Application/Chassis/velocity_planning.md)。

### 姿态和算法

- [INS_Task](RM2027-LFTemplate/RM2027-LFCore/4_Application/INS/app_ins.cpp) 初始化 BMI088。
  `INS_USE_MAHONY` 默认值为 0，使用四元数 EKF。设为 1 时进入 Mahony 分支。
  任务间通过 `LuojiaFox::system_state` 交换状态快照，该接口使用任务临界区。
- 矩阵运算用 `matrix::Matrix` 管理定长数据，或用 `matrix::View` 借用连续行优先数组。
  求逆后检查返回状态，视图版本会修改传入的临时矩阵。矩阵模块改编自 SJTU 交龙战队的矩阵库，
  保留 [MIT 许可证](RM2027-LFTemplate/RM2027-LFCore/1_Middleware/Algorithm/Matrix/LICENSE)。
- Kalman 和 EKF 在初始化时分配工作缓冲，周期更新时检查 `mat_status`。
  Force 分配器需由应用显式接入控制周期。接口示例、性能构建和 DWT 测时见 [LFCore 文档](RM2027-LFTemplate/RM2027-LFCore/README.md)。

## 开发与验证

### 让代码便于队友阅读

- 按职责放置代码。设备层负责收发和协议解析，应用层决定数据过期后如何处理。
  新模块可参考 [core_template.hpp](RM2027-LFTemplate/RM2027-LFCore/core_template.hpp)。
- 用名字说明含义和单位，如 `last_rx_ms`、`imu_yaw_deg`。复杂判断拆成有含义的步骤，
  把协议常量和时间阈值集中定义。注释解释设计原因、单位转换、并发约束和异常处理。
- 新增 C++ 文件使用 `lower_case.cpp` 和 `.hpp`，函数使用小驼峰，类型使用大驼峰。
  保留 HAL 回调、中断和 C 调用入口的原有签名与链接方式。仅格式化本次修改的代码，
  遵循 [.clang-format](RM2027-LFTemplate/.clang-format)、[.clang-tidy](RM2027-LFTemplate/.clang-tidy)
  与 [团队命名约定](RM2027-LFTemplate/style-team-main/advice.md)。

### 离线检查

改动固件后按受影响的角色构建。底盘安全状态机和速度规划器另有
[主机测试](RM2027-LFTemplate/tests)，编译与运行方法见上方各模块文档。

改动 [采集与绘图工具](skills/LuojiaFox/references/aresplot.md)
后，用 Python 3.10 或更高版本运行以下检查。绘图测试需要 `matplotlib`，未安装时会跳过。

```sh
python -B skills/LuojiaFox/scripts/aresplot_capture.py --config skills/LuojiaFox/references/aresplot-capture-example.json --check-config
python -B -m unittest discover -s skills/LuojiaFox/tests -v
```

上述 Python 测试只覆盖主机端工具，不连接实物。当前固件尚未确认支持 AresPlot 采集协议。
完整的改动范围、验证方法与提交规范见 [AGENTS.md](AGENTS.md)。
